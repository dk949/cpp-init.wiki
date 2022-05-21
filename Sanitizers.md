Sanitizers instrument the compiled code to raise runtime errors when certain
memory-unsafe operations are performed (like out-of-bounds access and memory
leaks).

When enabled, Clang and GCC will use the
[AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html),
[LeakSanitizer](https://clang.llvm.org/docs/LeakSanitizer.html) and
[UndefinedBehaviourSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html).
MSVC will only use
[AddressSanitizer](https://docs.microsoft.com/en-us/cpp/sanitizers/asan?view=msvc-170).
