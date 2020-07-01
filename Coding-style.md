This project uses the LLVM coding style.   
On Linux, `clang-format` can be used to quickly format all source files according to the LLVM standard:  
```bash
find . -regex '.*\.\(cc\|hh\|\)' -exec clang-format -style=llvm -i {} \;
```