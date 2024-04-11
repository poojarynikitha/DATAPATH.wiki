# DP Modified For Exceptions
* To manage exceptions in a multicyle datapath, three critical modifications are necessary:
* Implementing an Exception Program Counter (EPC) to capture the faulting instruction's address
* Introducing a Cause Register for identifying the exception's cause.
* Expanding the PC selection multiplexer to redirect execution to the exception handler.

<img width="700" alt="300" src="https://github.com/poojarynikitha/DATAPATH/assets/126642704/5c4b1859-116b-4262-a757-26a822ef1829">

## 1. Exception Program Counter (EPC):
**Purpose**: Stores the address of the instruction that caused the exception.

**Modification**: Since the Program Counter (PC) would have already moved past the offending instruction (incremented by 4), the original address needs to be recalculated by subtracting 4 from the current PC value.

**Implementation**: This is achieved by using an Arithmetic Logic Unit (ALU) operation, where PC and 4 are the operands, and the operation is subtraction. The result is then stored in the EPC. A control signal (likely named something like ew for EPC write) triggers storing the output of the ALU into the EPC.



