# Using the Framework
## Creating a Robot
Create a new class and have it extend RobotHardware. <br>
This is an abstract class so it should have methods that are required to be overridden.<br>

```java
public class RobotHardwareTutorial extends Robot Hardware
{
    @Override
    public abstract void initialize()
    {
    }

    @Override
    public abstract void teleop()
    {
    }
    @Override
    public abstract void addAutons()
    {
    }

    @Override
    public abstract String getName()
    {
    }
}
```
<br>
You can also optionally override logSmartDashboard() to log data to the SmartDashboard. Make sure to call the super() function. <br>

```java 
@Override
public void logSmartDashboard()
{
    //Your Smartdashboard code here
    super.logSmartDashboard();
}
```
