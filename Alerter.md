When a bot confronts a critical situation and cannot continue its operation or recover, go-sarah's alerting mechanism sends an alert to the administrator. Zero or more `sarah.Alerter` implementations can be registered to send alerts to desired destinations.

Anything that implements `sarah.Alerter` can be an alerter, and can be fed to `sarah.Runner` as `RunnerOption`. As a reference implementation, an [alerter](https://github.com/oklahomer/go-sarah/tree/master/alerter/line) that sends notification to LINE via [LINE Notify](https://notify-bot.line.me/en/) is provided. This can be used as below:

```go
config := line.NewConfig()
lineAlerter := line.New(config)

runnerConfig := sarah.NewConfig()
runner := sarah.NewRunner(runnerConfig, sarah.WithAlerter(lineAlerter))
```

By default, `Alerter.Alert` is called in a panic-proof manner. When alerter panics or returns error, `sarah.Runner` leaves a log and tries to send alert with next available `sarah.Alerter`. So this is recommended to register two or more `sarah.Alerter`