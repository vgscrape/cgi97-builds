# cgi97-builds

Builds and tests cgi97's Mac and Linux desktop apps on GitHub Actions. The source is private; this repo holds only the workflow.

Run it: `gh workflow run desktop -R vgscrape/cgi97-builds -f ref=<commit>`. It needs the secret `CGI97_SRC`, the private half of a read-only deploy key on vgscrape/cgi97.
