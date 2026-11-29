<img src="https://my-badges.github.io/my-badges/fix-3.png" alt="I did 3 sequential fixes." title="I did 3 sequential fixes." width="128">
<strong>I did 3 sequential fixes.</strong>
<br><br>

Commits:

- <a href="https://github.com/ksysoev/duet.nvim/commit/a4b7d3885075ace032285e3b41318884eea3b0ff">a4b7d38</a>: Fix round 3 review findings in the Claude-like fake

Tabs show as spaces so rows keep their width, submit is announced after the prompt is saved and drawn, cases assert on the drawn menu and summary frames instead of duet.log wording, and the ask case proves the second send is held through its on_done. Refs #99.
- <a href="https://github.com/ksysoev/duet.nvim/commit/5de8716df3c18751ea3608c239d36c08fc20a93e">5de8716</a>: Fix round 2 review findings in the Claude-like fake

Reply rows wrap after their prefix instead of being cut, dialog rows wrap at word boundaries as Claude Code does, a late paste joins a late slash command, paste summaries are forgotten after a submit and deleted whole, and the hidden-agent case proves nothing reached the dialog before the user answered it. Refs #99.
- <a href="https://github.com/ksysoev/duet.nvim/commit/ed3da685d3c820c0c3399fb4f4fdeb71e035c433">ed3da68</a>: Fix round 1 review findings in the Claude-like fake

The resize case now checks a fresh draw at the new size (it passed without a redraw), events come after the screen they announce, a half-written prompts line is not decoded, the 2.1.330 menu-below screen follows its capture, typed keys keep their order behind a delayed paste, and comments match the code. Refs #99.


Created by <a href="https://github.com/my-badges/my-badges">My Badges</a>