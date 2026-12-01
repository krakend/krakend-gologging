# krakend-gologging

Logger for KrakenD and the [Lura Project](https://luraproject.org/). See the [logging documentation](https://www.krakend.io/docs/logging/).

## How to use it

Import the package

	import "github.com/krakend/krakend-gologging"

After parsing the config file (here `cfg`), call the logger factory with the extra config of the system

	logger, _ := logging.NewLogger(cfg.ExtraConfig)

And the logger is ready to be injected

## Configuration

Add the `telemetry/logging` section to the service extra config.

Example:

	"extra": {
		"telemetry/logging": {
			"level":  "INFO",
			"prefix": "[KRAKEND]",
			"syslog": false,
			"stdout": true
		}
	}

1. `level`: name of the min log level to display
2. `prefix`: prefix to use with the application logs
3. `syslog`: enable logging over syslog
4. `stdout`: enable logging over the stdout
