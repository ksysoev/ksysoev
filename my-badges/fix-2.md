<img src="https://my-badges.github.io/my-badges/fix-2.png" alt="I did 2 sequential fixes." title="I did 2 sequential fixes." width="128">
<strong>I did 2 sequential fixes.</strong>
<br><br>

Commits:

- <a href="https://github.com/ksysoev/duet.nvim/commit/af84f96875d509722a4dc83c17ce6446fead62a3">af84f96</a>: Fix the third round of harness review findings

Failure dumps survive a crashed child: runner-side files are written
first and state.txt says whether the child was alive. The fake agent no
longer redraws its prompt after /exit, starts its resize handler before
reading the width, and never times out a partial paste-start marker. The
liveness checks use an RPC round trip, n_retry is documented as total
attempts, and the harness cases tolerate a case filter and have names.
- <a href="https://github.com/ksysoev/duet.nvim/commit/855a0798852f5d494df0dcfef1bf6e9c4f7fcff4">855a079</a>: Fix the second round of harness review findings

The fake agent keeps printed text on screen, shows control bytes in caret
notation, drops any unfinished escape prefix after a timeout and logs
ready/submit/escape events, so the parser case waits on events instead of a
fixed gap. The unit suite again collects tests/**/test_*.lua (minus
tests/e2e/). Failure dumps include a failing post_case hook's error and
read duet.log from the child's stdpath. The harness case plants its stale
artifact in a temp dir. tests/run.sh exits on INT/TERM and on a lookup error.


Created by <a href="https://github.com/my-badges/my-badges">My Badges</a>