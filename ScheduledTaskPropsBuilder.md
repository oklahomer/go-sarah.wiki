# Its Goal
[ScheduledTask wiki page](https://github.com/oklahomer/go-sarah/wiki/ScheduledTask) introduced that any implementation of `sarah.ScheduledTask` interface can be a scheduled task. That is the simplest form of `sarah.ScheduledTask` creation. Use of `sarah.ScheduledTaskPropsBuilder` is an alternate to construct `sarah.ScheduledTask` on the fly. Its goal is...
- to validate input and create a non-contradicting set of arguments to construct `sarah.ScheduledTask`
- to ease `sarah.ScheduledTask` creation by providing handy builder method without damaging customizability

To use [Live Configuration Update](https://github.com/oklahomer/go-sarah/wiki/Live-Configuration-Update), the use of `sarah.ScheduledTaskProps` returned from `ScheduledTaskPropsBuilder.Build` is required. This is covered in later section.

# Usage
## Basic
Here is the simplest form of `sarah.ScheduledTaskPropsBuilder` usage.

```go
var SlackProps = sarah.NewScheduledTaskPropsBuilder().
	BotType(slack.SLACK).
	Identifier("fixed_timer").
	Func(&timerConfig{}, func(_ context.Context) ([]*sarah.ScheduledTaskResult, error) {
		return []*sarah.ScheduledTaskResult{
			{
				Content:     "Howdy!!",
			},
		}, nil
	}).
 	DefaultDestination("#CHANNEL_ID_COMES_HERE").      
	Schedule("@every 1m").
	MustBuild()
```

## Live Configuration Update

## Returned sarah.ScheduledTaskProps