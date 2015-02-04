To just use the whole system to distribute a job, the following points need to be done:
 1. [Create input/output/settings objects](#initial-objects)
 2. [Create a handler](#create-handler)
 3. [Create a handler initializer](#create-handler-initializer)
 4. [Create a job script](#create-job-script)
 5. [Upload package](#upload-package)
 6. [Upload job script](#upload-job-script)

#### <a name="initial-objects"></a>1. Create input/output/settings objects
There are three objects (classes) which are needed by the server and a handler.
###### Input
The input object contains the individual values a job needs to run. It needs to be serializable by Json.Net and implement the decorator interface `IJobInput`.
An easy example for a simple calculator would be:
```csharp
public class CalculatorJobInput : IJobInput
{
	public int Number1 { get; set; }
	public int Number2 { get; set; }
}
```
###### Output
The output object contains the result of the job. It also needs to be serializable by Json.Net and implement the decorator interface `IJobOutput`.
An easy example for a simple calculator would be:
```csharp
public class CalculatorJobOutput : IJobOutput
{
	public int Result { get; set; }
}
```
###### Settings
Since multiple job scripts can use the same handler, there might be a need for small differences in the handlers for the different job scripts. To achieve this, there is a customizable settings object which is defined per job script and can be used to change the behavior of the handler. It also needs to be serializable by Json.Net and implement the decorator interface `IHandlerCustomSettings`.
An easy example for a simple calculator would be:
```csharp
public class CalculatorHandlerSettings : IHandlerCustomSettings
{
	public bool NegateResult { get; set; }
}
```

#### <a name="create-handler"></a>2. Create a handler
The handler contains the server code. It's main features are to generate jobs and process the results.

#### <a name="create-handler-initializer"></a>3. Create a handler initializer
#### <a name="create-job-script"></a>4. Create a job script
#### <a name="upload-package"></a>5. Upload package
#### <a name="upload-job-script"></a>6. Upload job script