# Usage Guide
The following article gives some short instructions about, how to use JLora to communicate with other users.<br>
There are also a few commands, which can be executed while JLora is running, which can get discovered in the [commands](#Commands) section.<br>
Your terminal background color should be dark to show everything correctly. Otherwise, bright Loggeroutputs could "disappear".<br>

# Start
0. Navigate into the .jar's directory.<br>
1. Start JLora with following command: <br>
```java -jar JLora.jar 0140```<br>
Where 0140 is the nodes address.<br>
2. Wait till the following message occures:<br>
```[JLora] - Software initialized. Listening for messages now.```

# Create a message
Type ```msg``` into the terminal and follow the instructions from JLora.<br>
You will get asked to enter a nodes address, which will be the receivers address.<br>
Now you can insert a message.<br>

# Commands
You can type following commands into the command terminal:

<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Functionality</th>
    </tr>
  </thead>
  <tbody>
<tr>
      <td>msg</td>
      <td>Sends a message to another node</td>
</tr>
<tr>
      <td>table</td>
      <td>Shows the current routing table</td>
</tr>
<tr>
      <td>drop</td>
      <td>Drops all entries of the current routing table</td>
</tr>
<tr>
      <td>help</td>
      <td>Shows all possible commands</td>
</tr>
<tr>
      <td>addr</td>
      <td>Shows the address of the own node</td>
</tr>
<tr>
      <td>dolog</td>
      <td>Enables the log output in the terminal. Is enabled by default. </td>
</tr>
<tr>
      <td>nolog</td>
      <td>Disables the log output in the terminal. The loggers will still write into the log files.</td>
</tr>
<tr>
      <td>colors</td>
      <td>Shows each loggername + color</td>
</tr>
<tr>
      <td>voltage</td>
      <td>Shows the current voltage level.</td>
</tr>
<tr>
      <td>volt:x</td>
      <td>Sets the voltage level. x should be between 5 and 20, where 20 is the highest value.</td>
</tr>
<tr>
      <td>exit</td>
      <td>Closes all streams and stops JLora.</td>
</tr>
  </tbody>
</table>

# Extensions

## Filters

## PropertyChangeSupports