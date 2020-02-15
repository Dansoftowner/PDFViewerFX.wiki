Sometimes, when you read a larger pdf document (maybe from a URL), it takes a little bit more time to read it than usuall.
That's why this library offers a tool called `ProcessListener` to show something to the user while the reading of the
pdf document is processing.

This tool called `ProcessListener` is a functional interface. It can take one boolean parameter wich is `true` if the 
process is finished or `false` if the process is not finished yet.
