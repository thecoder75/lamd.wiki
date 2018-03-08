To override any default configuration settings of **LAMD**, create a text file called `config.json` with all of the following entries.  Configure them to best match your setup:

```json
{
	"downloadPath": "/home/user/Downloads",
	"downloadChunks": 5,
	"downloadConcurrent": 3,
	"downloadTemplate": "%%replayid%%",
	"loopCycle": 30,
	"localPort": 8280,
	"console_output": true
}
```