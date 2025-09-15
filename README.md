In this i simply write the C code which takes the commands as input.
Input ::: "mkdir abc" 
then after tokenization ==> agrv[0] = "mkdir", argv[1] = "abc"
In this i handlled some build in commands like mkdir, cd, rmdir, rm, echo.
also created Interface that handles external commands(Itself they are processes) by using fork and execvp
also handlled some signals like SIGINT, SIGTSTP, SIGQUIT using sigaction(modern than signal).
