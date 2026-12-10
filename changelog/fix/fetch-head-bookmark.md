`jj git fetch` no longer imports a remote branch named `HEAD` as the bookmark
`HEAD@origin`, which could not be exported back to Git. An existing
`HEAD@origin` bookmark is removed by the next `jj git fetch`.
[#10774](https://github.com/jj-vcs/jj/issues/10774)
