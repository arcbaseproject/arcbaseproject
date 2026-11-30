<div align="center">

<img src="boot.svg" width="820" alt="Terminal booting: STORMZ ASCII logo, 'small software. full control.', and runit boot lines" />

<br />

<a href="#whoami"><code>whoami</code></a> ·
<a href="#uname"><code>uname -a</code></a> ·
<a href="#usr-bin"><code>ls /usr/bin</code></a> ·
<a href="#keypress"><code>strace keypress</code></a> ·
<a href="#curiosity"><code>/dev/curiosity</code></a> ·
<a href="#principles"><code>principles.txt</code></a> ·
<a href="#contact"><code>mail</code></a>

<br /><br />

<a href="mailto:stormz5m@proton.me"><img src="https://cdn.simpleicons.org/protonmail/8b949e" width="16" height="16" alt="Proton Mail" /></a>&nbsp; <a href="mailto:stormz5m@proton.me">email</a>
&nbsp;&nbsp;/&nbsp;&nbsp;
<a href="https://github.com/arcbaseproject?tab=repositories"><img src="https://cdn.simpleicons.org/github/8b949e" width="16" height="16" alt="GitHub" /></a>&nbsp; <a href="https://github.com/arcbaseproject?tab=repositories">repositories</a>

</div>

<br />

<sub>click any <code>$</code> line to run it</sub>

<a id="whoami"></a>
<details open>
<summary><code>$ whoami</code></summary>
<br />

I work in the layers most interfaces hide: kernels, syscalls, compositors, compilers, runtimes, and the path a keypress takes to reach a pixel.

I like small programs and source I can read in one sitting. Give me a system I can take apart by hand. If a simpler way to build it exists, I go looking for it.

</details>

<a id="uname"></a>
<details>
<summary><code>$ uname -a</code> <sub>(more or less)</sub></summary>
<br />

```yaml
os:         Void Linux
shell:      yash
workspace:  window managers over desktop environments
languages:  C, Zig, Go, Rust
interests:  Linux, BSD, Wayland, X11, compilers, browsers
approach:   read the source, break it, understand it, rebuild it
```

</details>

<a id="usr-bin"></a>
<details>
<summary><code>$ ls /usr/bin</code></summary>
<br />

<div align="center">

<sub>languages</sub><br /><br />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/c/c-original.svg" width="36" height="36" alt="C" title="C" />&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/zig/zig-original.svg" width="36" height="36" alt="Zig" title="Zig" />&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/go/go-original.svg" width="36" height="36" alt="Go" title="Go" />&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/rust/rust-original.svg" width="36" height="36" alt="Rust" title="Rust" />&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="36" height="36" alt="Python" title="Python" />&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="36" height="36" alt="TypeScript" title="TypeScript" />

<br /><br /><sub>systems &amp; tools</sub><br /><br />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" width="36" height="36" alt="Linux" title="Linux" />&nbsp;&nbsp;
<img src="https://cdn.simpleicons.org/voidlinux/478061" width="36" height="36" alt="Void Linux" title="Void Linux" />&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/freebsd/freebsd-original.svg" width="36" height="36" alt="FreeBSD" title="FreeBSD" />&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/neovim/neovim-original.svg" width="36" height="36" alt="Neovim" title="Neovim" />&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" width="36" height="36" alt="Git" title="Git" />&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" width="36" height="36" alt="Docker" title="Docker" />

</div>

</details>

<a id="keypress"></a>
<details>
<summary><code>$ strace -f keypress</code> <sub>follow one key down the stack</sub></summary>
<br />

You press <kbd>a</kbd>. Open each layer to go one level deeper.

<details>
<summary><code>[0] hardware</code> &nbsp;the keyboard controller scans its matrix</summary>
<blockquote>
The controller spots a closed switch, debounces it, and sends a USB HID report with scancode <code>0x04</code>.

<details>
<summary><code>[1] kernel</code> &nbsp;usbhid and evdev</summary>
<blockquote>
The <code>usbhid</code> driver decodes the report. <code>evdev</code> turns it into <code>EV_KEY KEY_A 1</code> and queues it on <code>/dev/input/eventN</code>.

<details>
<summary><code>[2] libinput</code> &nbsp;the compositor reads the device</summary>
<blockquote>
The compositor holds the device fd through <code>libseat</code> and calls <code>read(2)</code>. libinput hands it a keyboard event with a timestamp.

<details>
<summary><code>[3] compositor</code> &nbsp;xkbcommon and focus</summary>
<blockquote>
<code>xkb_state_key_get_one_sym()</code> maps keycode 38 to keysym <code>a</code> using your layout. The compositor picks the focused surface and sends <code>wl_keyboard.key</code> over the client's Unix socket.

<details>
<summary><code>[4] client</code> &nbsp;the app redraws</summary>
<blockquote>
The toolkit inserts <code>a</code> into a buffer, shapes the glyph, rasterizes it, and attaches a new <code>wl_buffer</code> to its surface with <code>wl_surface.commit</code>.

<details>
<summary><code>[5] scanout</code> &nbsp;the pixel</summary>
<blockquote>
The compositor composites the damaged region and flips the frame through KMS on the next vblank. Your monitor lights the glyph on its next refresh.

<br />

<code>exit 0</code>. You can read the source of every layer above. I keep doing that.
</blockquote>
</details>
</blockquote>
</details>
</blockquote>
</details>
</blockquote>
</details>
</blockquote>
</details>
</blockquote>
</details>

</details>

<a id="curiosity"></a>
<details>
<summary><code>$ ls /dev/curiosity</code></summary>
<br />

<table>
<tr>
<td width="50%" valign="top">

**`wm/`** window managers &amp; suckless<br />
dwm, dwl, tiny compositors, and how little a modern machine needs to boot into something useful.

</td>
<td width="50%" valign="top">

**`os/`** operating systems<br />
Linux internals, the BSDs, init systems, libc, boot, and distros built on different ideas of what a system should be.

</td>
</tr>
<tr>
<td valign="top">

**`lang/`** languages &amp; tools<br />
Compilers, parsers, memory management, fast CLIs, and dev tools that print hello without a framework.

</td>
<td valign="top">

**`web/`** browsers &amp; rendering<br />
WebKit, Servo, small browsers, and the hard problem of rendering the web without bundling an operating system.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**`ml/`** model internals<br />
Tokenizers, inference, runtime performance. I read the inference loop before I read the benchmark chart.

</td>
</tr>
</table>

</details>

<a id="principles"></a>
<details>
<summary><code>$ cat principles.txt</code></summary>
<br />

```text
01  Read the source before you trust the docs.
02  Add a dependency on purpose, or don't add it.
03  Write config a stranger can read.
04  Ship the small tool that works.
05  Make complexity justify itself.
```

</details>

<details>
<summary><code>$ ls ~/projects</code></summary>
<br />

Low-level experiments, CLI utilities, desktop tinkering, and half-built ideas I learned from. I left the good parts in the source.

<div align="center">
<br />
<img src="https://github-readme-stats.vercel.app/api?username=arcbaseproject&show_icons=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=3fb950&text_color=c9d1d9&hide_rank=true" height="150" alt="GitHub stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=arcbaseproject&layout=compact&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9" height="150" alt="Top languages" />
</div>

</details>

<br />

<div align="center">

<sub><code>$ git log --graph</code> &nbsp;watch the snake eat my commits</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/arcbaseproject/arcbaseproject/output/snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/arcbaseproject/arcbaseproject/output/snake.svg" width="100%" alt="Contribution graph with a snake eating the squares" />
</picture>

</div>

<br />

<a id="contact"></a>
<div align="center">

<sub>got a patch, a bug, or a systems problem you can't crack?</sub>

<a href="mailto:stormz5m@proton.me"><code>$ mail stormz5m@proton.me</code></a>

</div>
