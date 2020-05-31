## Settings for Aeotec Nano Dimmer that I found work well from me

<table>
<thead>
<tr>
<th>Parameter</th><th>Description</th><th>Value</th><th>Note</th>
</tr>
</tbody>
<tr><td>80</td><td>Notification report association group 1</td><td>Hail</td><td>probably 3, not sure</td></tr>
<tr><td>90</td><td>Enable / disable parameter 91/91</td><td>Enable</td><td></td></tr>
<tr><td>91</td><td>Minimum Change to send Report (watt)</td><td>5</td><td>I put 5 because I have a maximum load of 30W. Adjust as needed. Too low of a value might flood the zwave network.</td></tr>
<tr><td>92</td><td>Minimum Change to send Report (%)</td><td>3</td><td>See above comment. The same applies.</td></tr>
<tr><td>120</td><td>Set the external switch mode for S1</td><td>2-state switch mode</td><td>I put this for a temporary button. Not sure why it works this way.</td></tr>
<tr><td>131</td><td>Min brightness level</td><td>25</td><td>Test this and see what you like, depending on bulb type. Too low of a value might result in flickering, without the aeon small black load (forgot what it’s called)</td></tr>
<tr><td>132</td><td>Max brightness level</td><td>99</td><td></td></tr>
</tbody>
</table>