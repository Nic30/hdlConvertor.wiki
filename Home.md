Welcome to the hdlConvertor wiki!


# Developer FAQ

* debugging the python c++ extension
   * Can be done in any IDE or without.
   * In Eclipse add c++ application Debug configuration choose python as executable add script as a argument.
     And add -g3 to CXX flags in order to be able to debug module. Than the breakpoints in C source wiles should work as expected. 