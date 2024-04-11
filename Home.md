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

## 2. Cause Register:
**Purpose:** Holds a value indicating the cause of the exception, typically 0 or 1, to differentiate between types of exceptions.

**Implementation:** A simple register with a control signal for loading values into it. The specific value (0 or 1) is provided by the controller, which determines the type of exception that has occurred.

## 3. Alternative Source for Next PC Value:
**Modification:** The existing 3-input multiplexer, which selects the next value for the PC, is expanded to a 4-input multiplexer.

**Purpose:** Allows for the selection of the address of the exception handler as the next PC value, facilitating the transfer of control to exception handling routines.

## Overall Process:
These modifications ensure that when an exception occurs, the datapath can:

* Save the address of the problematic instruction,
* Identify the cause of the exception,
* And transfer control to the appropriate exception handler.
* This setup requires corresponding adjustments in the controller design to recognize when exceptions occur and to transition the machine to new states where these modified datapath components are utilized to handle the exceptions appropriately.

* By introducing these changes, the multicyle datapath becomes capable of handling exceptions, improving the robustness and reliability of the system by allowing it to respond to and recover from unexpected conditions during execution.

## Modified Controller
* The modifications to the control state diagram in the processor's controller design address how to handle conditions such as arithmetic overflows and undefined operations, aiming to enhance the system's robustness and reliability by ensuring graceful handling of exceptional circumstances.

<img width="700" alt="300" src="https://github.com/poojarynikitha/DATAPATH/assets/126642704/ab26eb49-206c-48c0-b493-d8f26db84acd">

### Handling Arithmetic Overflows
**Context**: The operation involves arithmetic (addition/subtraction) where there's a potential for overflow.

**Modification:** After performing the arithmetic operation, the decision to branch is postponed until after the result is potentially stored in the register file. This allows for the possibility of storing the arithmetic result even in the event of an overflow.

**Implication:** This approach provides flexibility for programmers who may want to use the overflowed result for some purpose. However, it also introduces the risk of contaminating the register file with erroneous values if the overflowed result is stored without any conditional checks. An alternative approach would be to branch immediately after detection of an overflow, preventing the storage of overflowed results unless explicitly handled.

### Handling Undefined Operations
**Context:** The point in the control flow where it's determined that an operation does not fit predefined, valid categories (like load, store, branch-equal (beq), or jump (j)).

**Modification:** Introducing a new branch in the control flow to handle undefined or illegal operations. This branch leads to a state specifically designed to address these cases.

**Implication:** This modification ensures that the system can gracefully handle illegal instructions by transferring control to a state where appropriate measures can be taken (such as throwing an exception or terminating the program), rather than allowing the processor to execute an undefined state or operation.

### Overall Impact of the Modifications

* These changes illustrate a refinement in the processor's ability to handle exceptional conditions more gracefully. By explicitly managing arithmetic overflows and undefined operations within the controller's state diagram, the modifications aim to improve the robustness and reliability of the system. 

* Such enhancements can be particularly important in environments requiring precise error handling and in scenarios where recovery from an error condition is necessary to ensure continued operation.













