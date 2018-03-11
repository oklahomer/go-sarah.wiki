`sarah.Command` interface represents a plugin that receives user input and returns response. `Command.Match` is called against user input in `Bot.Respond`. If it returns true, the command is considered "corresponds to user input," and hence its `Execute` method is called.

Any struct that satisfies `sarah.Command` interface can be fed to `Bot.AppendCommand` as a command. However `sarah.CommandPropsBuilder` is provided to easily implement Command interface on the fly. The use of `sarah.CommandPropsBuilder` has some advantages such as live configuration update. See [CommandPropsBuilder](https://github.com/oklahomer/go-sarah/wiki/CommandPropsBuilder) for detail.

The simplest form of `sarah.Command` implementation can be something like below:
```go
type HelloCommand struct {
}

func (hello *HelloCommand) Identifier() string {
	return "hello"
}

func (hello *HelloCommand) Execute(context.Context, sarah.Input) (*sarah.CommandResponse, error) {
	return slack.NewStringResponse("Hello!"), nil
}

func (hello *HelloCommand) InputExample() string {
	return ".hello"
}

func (hello *HelloCommand) Match(input sarah.Input) bool {
	return strings.TrimSpace(input.Message()) == ".hello"
}
```