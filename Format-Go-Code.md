# Formatting the Go Code
When formatting the go code using `go fmt` the changes shall not be visible in the pull request. Thus, there are two possibilities to prevent that formatting of the code is shown in the diff of the pull request:

1. Format your newly written go code using `go fmt` before comitting it to your feature branch.
2. Run go `go fmt ./...` in the develop branch (or master branch, depending on the workflow) as a clean up commit after merging the pull request.

Both methods can be used simultaneously as long as the changes do not result in the diff of the pull request.