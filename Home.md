# DP Modified For Exceptions
* To manage exceptions in a multicyle datapath, three critical modifications are necessary:
* Implementing an Exception Program Counter (EPC) to capture the faulting instruction's address
* Introducing a Cause Register for identifying the exception's cause.
* Expanding the PC selection multiplexer to redirect execution to the exception handler.

<img width="700" alt="300" src="https://github.com/poojarynikitha/DATAPATH/assets/126642704/5c4b1859-116b-4262-a757-26a822ef1829">


