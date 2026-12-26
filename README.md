# sealtap.dev

The web page [sealtap.dev](https://sealtap.dev). sealtap is the new name of
[nodkey](https://github.com/code6x/nodkey). This repository holds only the
page. The code is in the repository of nodkey.

- `index.html` - the first page. It is one file with no script, and it loads
  nothing from other sites.
- `sealtap/` - the address of the Go module (`go-import`). `go install` reads
  it, so do not move or rename these files.
- `CNAME` - the domain, for GitHub Pages.

GitHub Pages serves the branch `main` as it is. A change on `main` is on the
site after about a minute.
