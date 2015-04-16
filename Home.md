Welcome to the watchTimingAnalyzer wiki!
#Project goals
The goal of this project is to create an open-source watch timing analyzer which can perform the same basic functions that much more expensive proprietary solutions do. In order to make this project cross-platform, it will use the Qt toolkit and C++, so that it will work with Linux/Windows/OSX. 

#Current status
**Currently, nothing here works at all.** *If you are looking for a working application to time your watch, look elsewhere, and check back here later.* A proof of concept MATLAB script has been written for the algorithm, tests of QCustomPlot have been created, and unsuccessful attempts at using the QAudioInput class have been made. 

## Roadmap
Below is a summary of the development plan for this project 

1. Proof of concept for timing analyzer algorithm **done**
2. Select way of plotting everything **done** *QCustomPlot Selected*
3. Write an application which reads audio input and writes it to an array which could be further analyzed
4. Convert MATLAB analysis script to C++ and integrate with audio input code
5. Create user interface