# Description
The publisher allows for custom processors to be written in C++. These processors can be registered through a combination of config.json settings and registering them in main.cpp.

# Step-By-Step Example
## 1) Adding to config.json
Under data channels, add:
```json
         "odb-channel": {
            "enabled": true,
            "zmq-address": "tcp://127.0.0.1:5555",
            "name": "ODB",
            "publishes-per-batch": 1,
            "publishes-ignored-after-batch": 0,
            "num-events-in-circular-buffer": 2,
            "processors": [
                {
                    "processor": "RunNumberProcessor",
                    "command": "$MIDASSYS/bin/odbedit -c 'ls -v \"/Runinfo/Run number\" ' -q",
                    "period-ms": 1000
                }
            ]
```
This specified a new channel (topic) that will publish under name "ODB". It uses a custom processor "RunNumberProcessor" which runs the a command to grab the run number from MIDAS.

## 2) Create a new derived class of GeneralProcessor
You can also make a derived class of CommandProcessor, which is a derived class of GeneralProcessor.
Placing these files in the processors directory will automatically link them after recompiling. Otherwise, you must add links to the files in CMakeLists.txt
### RunNumberProcessor.h
```cpp
#ifndef RUNNUMBERPROCESSOR_H
#define RUNNUMBERPROCESSOR_H

#include "CommandProcessor.h"

class RunNumberProcessor : public CommandProcessor {
public:
    RunNumberProcessor(int verbose = 0, const CommandRunner& runner = CommandRunner(""));

    std::vector<std::string> getProcessedOutput() override;

private:
    int extractNumberFromOutput(const std::string& commandOutput);
};

#endif // RUNNUMBERPROCESSOR_H
```
Notice we must override `getProcessedOutput()` if we want custom implimentation. Other methods of GeneralProcessor or CommandProcessor can be overridden as well.
### RunNumberProcessor.cpp
```cpp
#include "RunNumberProcessor.h"
#include "ProjectPrinter.h"
#include <iostream>
#include <sstream>
#include <cstdlib>

RunNumberProcessor::RunNumberProcessor(int verbose, const CommandRunner& runner)
: CommandProcessor(verbose, runner) {
    // Additional initialization specific to RunNumberProcessor, if needed
}

std::vector<std::string> RunNumberProcessor::getProcessedOutput() {
    std::vector<std::string> result;

    // Execute the odbedit command
    std::string odbOutput = commandRunner.execute();

    //Extract value to int
    int extractedValue = extractNumberFromOutput(odbOutput);
    
    if (extractedValue != -1) {
        result.push_back(std::to_string(extractedValue));
    }

    return result;
}


int RunNumberProcessor::extractNumberFromOutput(const std::string& commandOutput) {
    // Remove leading and trailing whitespaces, if any
    std::string trimmedOutput = commandOutput;
    size_t start = commandOutput.find_first_not_of(" \t\n");
    size_t end = commandOutput.find_last_not_of(" \t\n");
    
    if (start != std::string::npos && end != std::string::npos) {
        trimmedOutput = commandOutput.substr(start, end - start + 1);
    } else {
        ProjectPrinter printer;
        printer.PrintWarning("Failed to extract run number. Empty or whitespace-only output.", __LINE__, __FILE__);
        return -1;
    }

    // Convert the trimmed string to an integer
    try {
        return std::atoi(trimmedOutput.c_str());
    } catch (const std::exception& e) {
        ProjectPrinter printer;
        printer.PrintWarning("Failed to extract run number. Conversion to integer failed.", __LINE__, __FILE__);
        return -1; 
    }
}
```
Here, since the RunNumberProcessor is derived from CommandProcessor, the "command" config automatically creates a CommandRunner that runs with period "period-ms". Since RunNumberProccessor uses the default implimentation of [isReadyForExecution](https://pioneer-experiment.github.io/midas_publisher/html/classCommandRunner.html#aff2a413e8906cbbc3fdb2f068eba82a4), it will be ready whenever the CommandRunner is ready. The returned result will be the run number (after some parsing and verification that it is indeed an integer).

## 3) Register the processor in main.cpp
In main.cpp there is a function you can edit:
```cpp
void registerProcessors(nlohmann::json config) {
    int verbose = config["general-settings"]["verbose"].get<int>();

    GeneralProcessorFactory& factory = GeneralProcessorFactory::Instance();

    factory.RegisterProcessor("GeneralProcessor", [verbose]() -> GeneralProcessor* { return new GeneralProcessor(verbose); });
    factory.RegisterProcessor("CommandProcessor", [verbose]() -> CommandProcessor* { return new CommandProcessor(verbose); });
    factory.RegisterProcessor("RunNumberProcessor", [verbose]() -> RunNumberProcessor* { return new RunNumberProcessor(verbose); });
}
```
This process links the string in the config to the class created. This allows for on the fly adjustments.

In more complex uses, one could pass the processor class the config to allow for more robust control.


