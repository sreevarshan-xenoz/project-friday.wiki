> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# The desktop

FRIDAY OS has its own keymap (Super+K lists it), Super+L locks (with face unlock
after `friday face setup`, below), and Super+Alt+G switches game mode. `friday doctor`
checks that everything is running; `friday report` writes a redacted bug report (versions, hardware as counts and sizes, `friday doctor`, the daemon's state and its log, from which any line that carried your words is cut).
FRIDAY OS's default look is the aperture bar: a ring at the top centre whose blades are your workspaces, over chamfered glass cards for answers and drawers. The ring's edge shows what FRIDAY is doing (listening, thinking, acting, waiting for your OK, error, private mode); `friday feature living-aperture off` leaves it showing only the workspaces. `friday shell style` lists the 14 looks and `friday shell style <name>` switches (for example `lean`); `friday theme` (`list`, `set <name>`, `apply`) carries the palette to the terminal, btop and the pickers.
In the default aperture look, the desktop CPU and memory rings (`friday shell system-widget on`) are drawn as iris blades that open with load, shut at idle and wide open when busy (`friday feature blade-gauges off` for plain rings).
`friday feature motion off` makes FRIDAY Shell change at once, with no sliding,
springing or pulsing; `friday.nomotion` on the installer's boot line keeps its
waiting screen still too.
In the aperture look the answer card and the drawers unfold from the ring at the top centre in a short scale and fade; `friday feature card-unfold off` keeps their plain motion.
In the aperture bar's workspace ring (Hyprland), Shift+click a blade sends the window in front to that workspace and stays where you are; Ctrl+Shift+click sends it and goes with it. Hover the ring for the reminder. `friday feature blade-move off` keeps a click to plain switching.
