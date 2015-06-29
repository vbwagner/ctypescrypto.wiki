Whenevery you access some openssl function from the code, argtypes and restype for this funciton should be specified.

Otherwise code would work on some platforms and mystically segfault on other. (Usially it does better on i386 and crashes on amd64).

Typically I do it at the end of module for all functions, used in the module, because there is no initialization code except for \_\_init\_\_.py, and even in \_\_init\_\_ no openssl functions are called from the initialization code.

If we do not access fields of OpenSSL structure directly (which is a good practice, but not always possible),
we use **c\_void\_p** to represent pointer to this structure. If structure is typically accessed via functions, but some methods need to peek into it directly, I use **c\_void\_p**, but **cast** it to appropriate **Structure** in these methods.

For byte buffers we use **c\_char\_p**, although it might not be so good practice.

For integer types most close ctypes equalents must be always used, because it is only way to ensure than integer of right size would be used. For pointers to int, use POINTER(c_int) or something alike.




