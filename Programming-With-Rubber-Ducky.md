The original docs have been unpublished and are only available using the Wayback Machine. We are republishing the docs here. Flipper Studio is in no way affiliated with or sponsored by the Rubber Ducky Programming language.

<div class="markdown-body">
                <ol>
<li>
<ul>
<li>
<h1>
<a id="user-content-ducky-script" class="anchor" href="#ducky-script" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Ducky Script</h1>
</li>
</ul>
</li>
</ol>
<p>Ducky Script is the language of the USB Rubber Ducky. Writing scripts for can be done from any common ascii text editor such as Notepad, vi, emacs, nano, gedit, kedit, TextEdit, etc.</p>
<h2>
<a id="user-content-syntax" class="anchor" href="#syntax" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Syntax</h2>
<p>Ducky Script syntax is simple. Each command resides on a new line and may have options follow. Commands are written in ALL CAPS, because ducks are loud and like to quack with pride. Most commands invoke keystrokes, key-combos or strings of text, while some offer delays or pauses. Below is a list of commands and their function, followed by some example usage.</p>
<p>Note: In the tables below //n// represents a number and //Char// represents characters A-Z, a-z.</p>
<h3>
<a id="user-content-rem" class="anchor" href="#rem" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>REM</h3>
<p>Similar to the REM command in Basic and other languages, lines beginning with REM will not be processed. REM is a comment.</p>
<table role="table">
<thead>
<tr>
<th>Command</th>
</tr>
</thead>
<tbody>
<tr>
<td>REM</td>
</tr>
</tbody>
</table>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="REM The next three lines execute a command prompt in Windows
GUI r
STRING cmd
ENTER"><pre class="notranslate"><code>REM The next three lines execute a command prompt in Windows
GUI r
STRING cmd
ENTER
</code></pre></div>
<h3>
<a id="user-content-default_delay-or-defaultdelay" class="anchor" href="#default_delay-or-defaultdelay" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>DEFAULT_DELAY or DEFAULTDELAY</h3>
<p>DEFAULT_DELAY or DEFAULTDELAY is used to define how long (milliseconds) to wait between each subsequent command. DEFAULT_DELAY must be issued at the beginning of the ducky script and is optional. Not specifying the DEFAULT_DELAY will result in faster execution of ducky scripts. This command is mostly useful when debugging.</p>
<table role="table">
<thead>
<tr>
<th>Command</th>
<th>Parameters</th>
</tr>
</thead>
<tbody>
<tr>
<td>DEFAULT_DELAY</td>
<td>0..-&gt;</td>
</tr>
<tr>
<td>DEFAULTDELAY</td>
<td>0..-&gt;</td>
</tr>
</tbody>
</table>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="DEFAULT_DELAY 100
REM delays 100ms between each subsequent command sequence"><pre class="notranslate"><code>DEFAULT_DELAY 100
REM delays 100ms between each subsequent command sequence
</code></pre></div>
<h3>
<a id="user-content-delay" class="anchor" href="#delay" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>DELAY</h3>
<p>DELAY creates a momentary pause in the ducky script. It is quite handy for creating a moment of pause between sequential commands that may take the target computer some time to process. DELAY time is specified in milliseconds from 1 to 10000. Multiple DELAY commands can be used to create longer delays.</p>
<table role="table">
<thead>
<tr>
<th>Command</th>
<th>Parameters</th>
</tr>
</thead>
<tbody>
<tr>
<td>DELAY</td>
<td>0..-&gt;</td>
</tr>
</tbody>
</table>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="DELAY 500
REM will wait 500ms before continuing to the next command."><pre class="notranslate"><code>DELAY 500
REM will wait 500ms before continuing to the next command.
</code></pre></div>
<h3>
<a id="user-content-string" class="anchor" href="#string" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>STRING</h3>
<p>STRING processes the text following taking special care to auto-shift. STRING can accept a single or multiple characters.</p>
<table role="table">
<thead>
<tr>
<th>Command</th>
<th>Parameters</th>
</tr>
</thead>
<tbody>
<tr>
<td>STRING</td>
<td>a...z A...Z 0..9 !...) `~ += _- "' :; &lt;, &gt;. ?/ \ and pipe</td>
</tr>
</tbody>
</table>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="GUI r
DELAY 500
STRING notepad.exe
ENTER
DELAY 1000
STRING Hello World!"><pre class="notranslate"><code>GUI r
DELAY 500
STRING notepad.exe
ENTER
DELAY 1000
STRING Hello World!
</code></pre></div>
<h3>
<a id="user-content-windows-or-gui" class="anchor" href="#windows-or-gui" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>WINDOWS or GUI</h3>
<p>Emulates the Windows-Key, sometimes referred to as the Super-key.</p>
<table role="table">
<thead>
<tr>
<th>Command</th>
<th>Optional Parameters</th>
</tr>
</thead>
<tbody>
<tr>
<td>GUI</td>
<td>Single Char</td>
</tr>
<tr>
<td>WINDOWS</td>
<td>Single Char</td>
</tr>
</tbody>
</table>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="GUI r
REM will hold the Windows-key and press r, on windows systems resulting in the Run menu."><pre class="notranslate"><code>GUI r
REM will hold the Windows-key and press r, on windows systems resulting in the Run menu.
</code></pre></div>
<h3>
<a id="user-content-menu-or-app" class="anchor" href="#menu-or-app" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>MENU or APP</h3>
<p>Emulates the App key, sometimes referred to as the menu key or context menu key. On Windows systems this is similar to the SHIFT F10 key combo, producing the menu similar to a right-click.</p>
<table role="table">
<thead>
<tr>
<th>Command</th>
</tr>
</thead>
<tbody>
<tr>
<td>APP</td>
</tr>
<tr>
<td>MENU</td>
</tr>
</tbody>
</table>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="GUI d
MENU
STRING v
STRING d"><pre class="notranslate"><code>GUI d
MENU
STRING v
STRING d
</code></pre></div>
<p>//Switch to desktop, pull up context menu and choose actions v, then d toggles displaying Windows desktop icons//</p>
<h3>
<a id="user-content-shift" class="anchor" href="#shift" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>SHIFT</h3>
<p>Unlike CAPSLOCK, cruise control for cool, the SHIFT command can be used when navigating fields to select text, among other functions.</p>
<table role="table">
<thead>
<tr>
<th>Command</th>
<th>Optional Parameter</th>
</tr>
</thead>
<tbody>
<tr>
<td>SHIFT</td>
<td>DELETE, HOME, INSERT, PAGEUP, PAGEDOWN, WINDOWS, GUI, UPARROW, DOWNARROW, LEFTARROW, RIGHTARROW, TAB</td>
</tr>
</tbody>
</table>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="SHIFT INSERT
REM this is paste for most operating systems"><pre class="notranslate"><code>SHIFT INSERT
REM this is paste for most operating systems
</code></pre></div>
<h3>
<a id="user-content-alt" class="anchor" href="#alt" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>ALT</h3>
<p>Found to the left of the space key on most keyboards, the ALT key is instrumental in many automation operations. ALT is envious of CONTROL</p>
<table role="table">
<thead>
<tr>
<th>Command</th>
<th>Optional Parameter</th>
</tr>
</thead>
<tbody>
<tr>
<td>ALT</td>
<td>END, ESC, ESCAPE, F1...F12, Single Char, SPACE, TAB</td>
</tr>
</tbody>
</table>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="GUI r
DELAY 50
STRING notepad.exe
ENTER
DELAY 100
STRING Hello World
ALT f
STRING s
REM alt-f pulls up the File menu and s saves. This two keystroke combo is why ALT is jealous of CONTROL's leetness and CTRL+S"><pre class="notranslate"><code>GUI r
DELAY 50
STRING notepad.exe
ENTER
DELAY 100
STRING Hello World
ALT f
STRING s
REM alt-f pulls up the File menu and s saves. This two keystroke combo is why ALT is jealous of CONTROL's leetness and CTRL+S
</code></pre></div>
<h3>
<a id="user-content-control-or-ctrl" class="anchor" href="#control-or-ctrl" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>CONTROL or CTRL</h3>
<p>The king of key-combos, CONTROL is all mighty.</p>
<table role="table">
<thead>
<tr>
<th>Command</th>
<th>Optional Parameters</th>
</tr>
</thead>
<tbody>
<tr>
<td>CONTROL</td>
<td>BREAK, PAUSE, F1...F12, ESCAPE, ESC, Single Char</td>
</tr>
<tr>
<td>CTRL</td>
<td>BREAK, PAUSE, F1...F12, ESCAPE, ESC, Single Char</td>
</tr>
</tbody>
</table>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="CONTROL ESCAPE
REM this is equivalent to the GUI key in Windows"><pre class="notranslate"><code>CONTROL ESCAPE
REM this is equivalent to the GUI key in Windows
</code></pre></div>
<h3>
<a id="user-content-arrow-keys" class="anchor" href="#arrow-keys" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Arrow Keys</h3>
<table role="table">
<thead>
<tr>
<th>Command</th>
</tr>
</thead>
<tbody>
<tr>
<td>DOWNARROW or DOWN</td>
</tr>
<tr>
<td>LEFTARROW or LEFT</td>
</tr>
<tr>
<td>RIGHTARROW or RIGHT</td>
</tr>
<tr>
<td>UPARROW or UP</td>
</tr>
</tbody>
</table>
<h3>
<a id="user-content-extended-commands" class="anchor" href="#extended-commands" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Extended Commands</h3>
<table role="table">
<thead>
<tr>
<th>Command</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td>BREAK or PAUSE</td>
<td>For the infamous combo CTRL BREAK</td>
</tr>
<tr>
<td>CAPSLOCK</td>
<td>Cruise control for cool. Toggles</td>
</tr>
<tr>
<td>DELETE</td>
<td></td>
</tr>
<tr>
<td>END</td>
<td>When will it ever</td>
</tr>
<tr>
<td>ESC or ESCAPE</td>
<td>You can never</td>
</tr>
<tr>
<td>HOME</td>
<td>There's no place like</td>
</tr>
<tr>
<td>INSERT</td>
<td></td>
</tr>
<tr>
<td>NUMLOCK</td>
<td>Toggles number lock</td>
</tr>
<tr>
<td>PAGEUP</td>
<td></td>
</tr>
<tr>
<td>PAGEDOWN</td>
<td></td>
</tr>
<tr>
<td>PRINTSCREEN</td>
<td>Typically takes screenshots</td>
</tr>
<tr>
<td>SCROLLLOCK</td>
<td>Hasn't been nearly as useful since the GUI was invented</td>
</tr>
<tr>
<td>SPACE</td>
<td>the final frontier</td>
</tr>
<tr>
<td>TAB</td>
<td>not just a cola</td>
</tr>
<tr>
<td>FN</td>
<td>another modifier key</td>
</tr>
</tbody>
</table>
<h3>
<a id="user-content-repeat" class="anchor" href="#repeat" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>REPEAT</h3>
<p>Repeats the last command n times</p>
<table role="table">
<thead>
<tr>
<th>Command</th>
<th>n</th>
</tr>
</thead>
<tbody>
<tr>
<td>REPEAT</td>
<td>number of times to repeat</td>
</tr>
</tbody>
</table>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="DOWN
REPEAT 100 
REM The previous command is repeated 100 times (thus performed 101 times total)"><pre class="notranslate"><code>DOWN
REPEAT 100 
REM The previous command is repeated 100 times (thus performed 101 times total)
</code></pre></div>
<h2>
<a id="user-content-compiling" class="anchor" href="#compiling" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Compiling</h2>
<p>Ducky Scripts are compiled into hex files ready to be named inject.bin and moved to the root of a microSD card for execution by the USB Rubber Ducky. This is done with the tool <a class="internal present" href="/web/20220816200129/http://github.com/hak5darren/USB-Rubber-Ducky/wiki/Duckencoder">duckencoder</a>.</p>
<p><a class="internal present" href="/web/20220816200129/http://github.com/hak5darren/USB-Rubber-Ducky/wiki/Duckencoder">duckencoder</a> is a cross-platform command-line Java program which converts the Ducky Script syntax into hex files. Usage is:</p>
<p>As of <a class="internal present" href="/web/20220816200129/http://github.com/hak5darren/USB-Rubber-Ducky/wiki/Duckencoder">duckencoder</a> 1.X usage is:</p>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="usage: duckencode -i [file ..]			encode specified file
or: duckencode -i [file ..] -o [file ..]	encode to specified file"><pre class="notranslate"><code>usage: duckencode -i [file ..]			encode specified file
or: duckencode -i [file ..] -o [file ..]	encode to specified file
</code></pre></div>
<p>For example on a Linux system:</p>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="java -jar duckencoder.jar -i exploit.txt -o /media/microsdcard/inject.bin"><pre class="notranslate"><code>java -jar duckencoder.jar -i exploit.txt -o /media/microsdcard/inject.bin
</code></pre></div>

              </div>