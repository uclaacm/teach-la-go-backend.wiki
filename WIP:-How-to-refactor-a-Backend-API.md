[Here is an example PR](https://github.com/uclaacm/teach-la-go-backend/pull/57/files) which

You will most likely be assigned a single function, such as `db#DB.GetUser`, to refactor into a handler function.

The first step you will take is likely to simply copy-paste the old function into the corresponding `handler` file, or creating one if it does not exist (e.g. `db/program.go` -> `handler/program.go`).

Next, you will want to replace any direct calls to the firebase API present in the function with the TLADB equivalents. There's no simple 100% consistent method to find these, but here is an example