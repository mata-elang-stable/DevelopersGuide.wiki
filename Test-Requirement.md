# Test Items
This Mata Elang Stable is required to have the same quality as industrial products. The Mata Elang Stable mainly consists of the combination of OSS software. Therefore, the following test items are required to be done by each **developer** and **committer**. 

- [1. Developer's Task](https://github.com/Mata-Elang-Stable/DevelopersGuide/wiki/Testing/#1-developers-task)
  - [1-1. Unit Test](https://github.com/Mata-Elang-Stable/DevelopersGuide/wiki/Testing/#1-1-unit-test)
  - [1-2. Connectivity Test](https://github.com/Mata-Elang-Stable/DevelopersGuide/wiki/Testing/#1-2-connectivity-test)
- [2. Committer's Task](https://github.com/Mata-Elang-Stable/DevelopersGuide/wiki/Testing/#2-committers-task)
  - [2-1. System Testing](https://github.com/Mata-Elang-Stable/DevelopersGuide/wiki/Testing/#2-1-system-testing)
  - [2-2. Stability Testing](https://github.com/Mata-Elang-Stable/DevelopersGuide/wiki/Testing/#2-2-stability-testing)
  - [2-3. Simulator Attack Testing](https://github.com/Mata-Elang-Stable/DevelopersGuide/wiki/Testing/#2-3-simulator-attack-testing)

> ***NOTE:** **Developers** are encouraged to **cooperate with the committer's testing** as much as possible.*

# 1. Developer's Task
### 1-1. Unit Test
Test the individual components at the code level to ensure they work as designed. 
- White Box Test
- Exception Handling Test

> ***NOTE:** The target value of **test coverage** should be about **90% or more***

### 1-2. Connectivity Test
Test the connection with other modules.


# 2. Committer's Task
### 2-1. System Testing
Test the completed and integrated system to ensure it meets requirements before the product is pushed into production.

### 2-2. Stability Testing
To ensure that Mata Elang Stable runs for a long period at the expected load time to minimize administrative intervention.

### 2-3. Simulator Attack Testing
To confirm attack detection by using tcpreplay which regenerates a pcap containing attack scenarios.

[>> Back to HOME](https://github.com/Mata-Elang-Stable/DevelopersGuide/wiki)