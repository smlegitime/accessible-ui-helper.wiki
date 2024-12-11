# Long-term
* To extend to frameworks other than Vanilla projects, share DOM (or event diagram) with the back-end. The back-end will need to know which actions led to a change in the DOM that triggered a violation
* Add a database layer for user accounts, and history management
* Provide more LLMs to choose from to generate fixes

# Short-term
* Edit code highlights to capture only code that triggered the violation, not other formatting changes returned by the LLM
* (FIXED) Look into ERR_CONNECTION_REFUSED returned by the nginx server in the _accui_ hosted virtual machine in the CS department.