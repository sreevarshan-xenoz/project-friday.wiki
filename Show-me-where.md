> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Show me where

Ask "where's output devices?" or "show me the save button" in the ask box, or run `friday where <what>` (`friday show` works too), and FRIDAY Shell draws a ring round that control in the window in front, with a label, for six seconds. It works in apps that show their controls to the accessibility bus (GTK and Qt apps on Hyprland); in a web page the browser extension outlines the thing instead. When the app doesn't show its controls, FRIDAY says so.

FRIDAY looks for the words of your question in the names of the window's buttons, tabs and menu items first, on this computer, and nothing is sent. Only when that doesn't settle it (two buttons called Save, or "where's dark mode?") is the model asked. It is sent the app's name and the window's title, your question, and a list of at most 80 control names, each with the name of what it sits in (a toolbar, a page), each cut at 80 characters and with secrets masked. It is told the names are data and answers with an id from that list; it never gives a place, and the place is read again from the accessibility bus just before the ring is drawn. If you moved to another window meanwhile, FRIDAY says so and draws nothing.

Never sent: the values of fields, text boxes, documents, list items (file names, email subjects), password and card fields, hidden or off-screen controls, other windows, or a screenshot. Typing the command, or asking "where's ..." in the ask box, is your go-ahead for that one look. A private window is not read at all. In private mode only a local model may see the names (with none set up, FRIDAY says so and sends nothing; a name that matches your words needs no model and still works). After `friday panic` nothing is read. Each question that reached a model is a line in `friday sent` (the host and the size, never the names).

The switch is `show-me`, on by default because it only ever runs when you ask: `friday feature show-me off` turns it off (Settings > Features on Windows; the Windows ring itself is not there yet).
