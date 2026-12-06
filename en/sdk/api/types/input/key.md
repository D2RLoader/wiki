---
title: Input::Key
description: >-
  Names the stable Windows virtual-key values that D2R uses. D2RLoader uses them
  for action bindings. D2R's private modifier encoding is not part of the plugin
  ABI.
published: true
date: '2026-12-06T23:08:45.494Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:45.494Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>Native (D2R)</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/input.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>Leaves an action binding empty. Use Modifier::None with this value.</td></tr>
<tr><td><span class="d2rl-type">Backspace</span></td><td>8</td><td>The Backspace key, distinct from Delete.</td></tr>
<tr><td><span class="d2rl-type">Tab</span></td><td>9</td><td>The Tab key, without any modifier bits.</td></tr>
<tr><td><span class="d2rl-type">Enter</span></td><td>13</td><td>The Enter virtual-key code, also named Return.</td></tr>
<tr><td><span class="d2rl-type">Shift</span></td><td>16</td><td>Either Shift key in a key event. Action bindings cannot use this as their main key. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
<tr><td><span class="d2rl-type">Control</span></td><td>17</td><td>Either Ctrl key in a key event. Action bindings cannot use this as their main key. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
<tr><td><span class="d2rl-type">Alt</span></td><td>18</td><td>Either Alt key in a key event. Action bindings cannot use this as their main key. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
<tr><td><span class="d2rl-type">Pause</span></td><td>19</td><td>The Pause key, often labeled Pause/Break.</td></tr>
<tr><td><span class="d2rl-type">CapsLock</span></td><td>20</td><td>The Caps Lock key, not the current capitalization state.</td></tr>
<tr><td><span class="d2rl-type">Space</span></td><td>32</td><td>The space bar, as a key rather than a text character.</td></tr>
<tr><td><span class="d2rl-type">PageUp</span></td><td>33</td><td>The Page Up navigation key.</td></tr>
<tr><td><span class="d2rl-type">PageDown</span></td><td>34</td><td>The Page Down navigation key.</td></tr>
<tr><td><span class="d2rl-type">End</span></td><td>35</td><td>The End navigation key.</td></tr>
<tr><td><span class="d2rl-type">Home</span></td><td>36</td><td>The Home navigation key.</td></tr>
<tr><td><span class="d2rl-type">Print</span></td><td>42</td><td>The Windows Print virtual-key code, distinct from PrintScreen.</td></tr>
<tr><td><span class="d2rl-type">PrintScreen</span></td><td>44</td><td>The Print Screen key. Windows calls this virtual-key code Snapshot.</td></tr>
<tr><td><span class="d2rl-type">Insert</span></td><td>45</td><td>The Insert key, often labeled Ins.</td></tr>
<tr><td><span class="d2rl-type">Delete</span></td><td>46</td><td>The Delete key, often labeled Del.</td></tr>
<tr><td><span class="d2rl-type">Help</span></td><td>47</td><td>The dedicated Help key, distinct from F1.</td></tr>
<tr><td><span class="d2rl-type">Number0</span></td><td>48</td><td>The 0 key on the main keyboard.</td></tr>
<tr><td><span class="d2rl-type">Number1</span></td><td>49</td><td>The 1 key on the main keyboard.</td></tr>
<tr><td><span class="d2rl-type">Number2</span></td><td>50</td><td>The 2 key on the main keyboard.</td></tr>
<tr><td><span class="d2rl-type">Number3</span></td><td>51</td><td>The 3 key on the main keyboard.</td></tr>
<tr><td><span class="d2rl-type">Number4</span></td><td>52</td><td>The 4 key on the main keyboard.</td></tr>
<tr><td><span class="d2rl-type">Number5</span></td><td>53</td><td>The 5 key on the main keyboard.</td></tr>
<tr><td><span class="d2rl-type">Number6</span></td><td>54</td><td>The 6 key on the main keyboard.</td></tr>
<tr><td><span class="d2rl-type">Number7</span></td><td>55</td><td>The 7 key on the main keyboard.</td></tr>
<tr><td><span class="d2rl-type">Number8</span></td><td>56</td><td>The 8 key on the main keyboard.</td></tr>
<tr><td><span class="d2rl-type">Number9</span></td><td>57</td><td>The 9 key on the main keyboard.</td></tr>
<tr><td><span class="d2rl-type">A</span></td><td>65</td><td>The A letter key.</td></tr>
<tr><td><span class="d2rl-type">B</span></td><td>66</td><td>The B letter key.</td></tr>
<tr><td><span class="d2rl-type">C</span></td><td>67</td><td>The C letter key.</td></tr>
<tr><td><span class="d2rl-type">D</span></td><td>68</td><td>The D letter key.</td></tr>
<tr><td><span class="d2rl-type">E</span></td><td>69</td><td>The E letter key.</td></tr>
<tr><td><span class="d2rl-type">F</span></td><td>70</td><td>The F letter key.</td></tr>
<tr><td><span class="d2rl-type">G</span></td><td>71</td><td>The G letter key.</td></tr>
<tr><td><span class="d2rl-type">H</span></td><td>72</td><td>The H letter key.</td></tr>
<tr><td><span class="d2rl-type">I</span></td><td>73</td><td>The I letter key.</td></tr>
<tr><td><span class="d2rl-type">J</span></td><td>74</td><td>The J letter key.</td></tr>
<tr><td><span class="d2rl-type">K</span></td><td>75</td><td>The K letter key.</td></tr>
<tr><td><span class="d2rl-type">L</span></td><td>76</td><td>The L letter key.</td></tr>
<tr><td><span class="d2rl-type">M</span></td><td>77</td><td>The M letter key.</td></tr>
<tr><td><span class="d2rl-type">N</span></td><td>78</td><td>The N letter key.</td></tr>
<tr><td><span class="d2rl-type">O</span></td><td>79</td><td>The O letter key.</td></tr>
<tr><td><span class="d2rl-type">P</span></td><td>80</td><td>The P letter key.</td></tr>
<tr><td><span class="d2rl-type">Q</span></td><td>81</td><td>The Q letter key.</td></tr>
<tr><td><span class="d2rl-type">R</span></td><td>82</td><td>The R letter key.</td></tr>
<tr><td><span class="d2rl-type">S</span></td><td>83</td><td>The S letter key.</td></tr>
<tr><td><span class="d2rl-type">T</span></td><td>84</td><td>The T letter key.</td></tr>
<tr><td><span class="d2rl-type">U</span></td><td>85</td><td>The U letter key.</td></tr>
<tr><td><span class="d2rl-type">V</span></td><td>86</td><td>The V letter key.</td></tr>
<tr><td><span class="d2rl-type">W</span></td><td>87</td><td>The W letter key.</td></tr>
<tr><td><span class="d2rl-type">X</span></td><td>88</td><td>The X letter key.</td></tr>
<tr><td><span class="d2rl-type">Y</span></td><td>89</td><td>The Y letter key.</td></tr>
<tr><td><span class="d2rl-type">Z</span></td><td>90</td><td>The Z letter key.</td></tr>
<tr><td><span class="d2rl-type">Numpad0</span></td><td>96</td><td>The 0 key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Numpad1</span></td><td>97</td><td>The 1 key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Numpad2</span></td><td>98</td><td>The 2 key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Numpad3</span></td><td>99</td><td>The 3 key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Numpad4</span></td><td>100</td><td>The 4 key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Numpad5</span></td><td>101</td><td>The 5 key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Numpad6</span></td><td>102</td><td>The 6 key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Numpad7</span></td><td>103</td><td>The 7 key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Numpad8</span></td><td>104</td><td>The 8 key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Numpad9</span></td><td>105</td><td>The 9 key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Multiply</span></td><td>106</td><td>The asterisk key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Add</span></td><td>107</td><td>The plus key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Subtract</span></td><td>109</td><td>The minus key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Decimal</span></td><td>110</td><td>The decimal separator key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">Divide</span></td><td>111</td><td>The slash key on the numeric keypad.</td></tr>
<tr><td><span class="d2rl-type">F1</span></td><td>112</td><td>Function key F1, distinct from the dedicated Help key.</td></tr>
<tr><td><span class="d2rl-type">F2</span></td><td>113</td><td>Function key F2.</td></tr>
<tr><td><span class="d2rl-type">F3</span></td><td>114</td><td>Function key F3.</td></tr>
<tr><td><span class="d2rl-type">F4</span></td><td>115</td><td>Function key F4.</td></tr>
<tr><td><span class="d2rl-type">F5</span></td><td>116</td><td>Function key F5.</td></tr>
<tr><td><span class="d2rl-type">F6</span></td><td>117</td><td>Function key F6.</td></tr>
<tr><td><span class="d2rl-type">F7</span></td><td>118</td><td>Function key F7.</td></tr>
<tr><td><span class="d2rl-type">F8</span></td><td>119</td><td>Function key F8.</td></tr>
<tr><td><span class="d2rl-type">F9</span></td><td>120</td><td>Function key F9.</td></tr>
<tr><td><span class="d2rl-type">F10</span></td><td>121</td><td>Function key F10.</td></tr>
<tr><td><span class="d2rl-type">F11</span></td><td>122</td><td>Function key F11.</td></tr>
<tr><td><span class="d2rl-type">F12</span></td><td>123</td><td>Function key F12.</td></tr>
<tr><td><span class="d2rl-type">F13</span></td><td>124</td><td>Function key F13.</td></tr>
<tr><td><span class="d2rl-type">F14</span></td><td>125</td><td>Function key F14.</td></tr>
<tr><td><span class="d2rl-type">F15</span></td><td>126</td><td>Function key F15.</td></tr>
<tr><td><span class="d2rl-type">F16</span></td><td>127</td><td>Function key F16.</td></tr>
<tr><td><span class="d2rl-type">F17</span></td><td>128</td><td>Function key F17.</td></tr>
<tr><td><span class="d2rl-type">F18</span></td><td>129</td><td>Function key F18.</td></tr>
<tr><td><span class="d2rl-type">F19</span></td><td>130</td><td>Function key F19.</td></tr>
<tr><td><span class="d2rl-type">F20</span></td><td>131</td><td>Function key F20.</td></tr>
<tr><td><span class="d2rl-type">F21</span></td><td>132</td><td>Function key F21.</td></tr>
<tr><td><span class="d2rl-type">F22</span></td><td>133</td><td>Function key F22.</td></tr>
<tr><td><span class="d2rl-type">F23</span></td><td>134</td><td>Function key F23.</td></tr>
<tr><td><span class="d2rl-type">F24</span></td><td>135</td><td>Function key F24.</td></tr>
<tr><td><span class="d2rl-type">ScrollLock</span></td><td>145</td><td>The Scroll Lock key, not the current lock state.</td></tr>
<tr><td><span class="d2rl-type">Semicolon</span></td><td>186</td><td>The semicolon and colon key on a US layout.</td></tr>
<tr><td><span class="d2rl-type">Equals</span></td><td>187</td><td>The equals and plus key on a US layout, distinct from keypad Add.</td></tr>
<tr><td><span class="d2rl-type">Comma</span></td><td>188</td><td>The comma and less-than key on a US layout.</td></tr>
<tr><td><span class="d2rl-type">Minus</span></td><td>189</td><td>The hyphen and underscore key on a US layout, distinct from keypad Subtract.</td></tr>
<tr><td><span class="d2rl-type">Period</span></td><td>190</td><td>The period and greater-than key on a US layout, distinct from keypad Decimal.</td></tr>
<tr><td><span class="d2rl-type">Slash</span></td><td>191</td><td>The slash and question mark key on a US layout, distinct from keypad Divide.</td></tr>
<tr><td><span class="d2rl-type">Backquote</span></td><td>192</td><td>The grave accent and tilde key on a US layout.</td></tr>
<tr><td><span class="d2rl-type">LeftBracket</span></td><td>219</td><td>The left square bracket and left brace key on a US layout.</td></tr>
<tr><td><span class="d2rl-type">Backslash</span></td><td>220</td><td>The backslash and vertical bar key on a US layout.</td></tr>
<tr><td><span class="d2rl-type">RightBracket</span></td><td>221</td><td>The right square bracket and right brace key on a US layout.</td></tr>
<tr><td><span class="d2rl-type">Quote</span></td><td>222</td><td>The apostrophe and double quote key on a US layout.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/input/binding">Input::Binding</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/input">All types of D2RLPlugin/input.h</a></p>

