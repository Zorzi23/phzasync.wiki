## Operational Modes

phzasync supports two main operational modes, each with its unique approach to asynchronous execution:

### 1. ASYNC_BUFFER_REQUEST_EXECUTION

In this mode, phzasync creates temporary files based on the directory specified in the `config.json` file. These files, known as process files, contain the code to be executed asynchronously. The process file is then passed as a POST parameter in a request to a default endpoint. This endpoint is requested using cURL, which terminates the main connection immediately to allow the rest of the code to execute in the background. Upon receiving the request, the endpoint requires the process file with the process ID passed in the request.

#### Usage:

This mode is suitable for scenarios where more complex asynchronous operations are required, such as executing lengthy or resource-intensive tasks without blocking the main execution thread.

### 2. Simple Background Execution

In the Simple Background Execution mode, the main connection is terminated at the end of the PHP code execution. The code of each task is then iterated and executed in the background, one by one. This mode is recommended for basic asynchronous processes where simplicity and ease of implementation are prioritized.

#### Usage:

This mode is suitable for implementing straightforward asynchronous tasks that do not require complex setup or interaction with external services.

### Choosing the Right Mode

When deciding which mode to use, consider the complexity of your asynchronous tasks and the desired level of control over the execution process. For more advanced scenarios with multiple tasks or dependencies, the ASYNC_BUFFER_REQUEST_EXECUTION mode provides greater flexibility and control. On the other hand, for simpler asynchronous operations, the Simple Background Execution mode offers a straightforward and efficient solution.