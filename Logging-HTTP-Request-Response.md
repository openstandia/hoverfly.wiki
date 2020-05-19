# Logging HTTP Request/Response

## Motivation (Why we made it)

For integration test, we need the communication log between tested application and mock server in order to review the failed test cases or just save as evidence.

## Design

A bool flag `-log-http` should be added to toggle logging HTTP reqeust/response between "enabled" and "disabled".

### Example

To launch a mock server

```cmd
hoverfly -webserver -log-http
hoverctl start webserver --log-http
```

Output：

plaintext

```
INFO[2020-05-19T10:51:35+09:00] HTTP Message:                                   Destination="localhost:8500" Method=GET Path=/ RequestBody="{\"test\":\"日本語ddd\",\"account\":{\"username\":\"xxxxxaaffaakkkk\",\"password\":\"xxxxxxxxxx\"}}" RequestHeader="map[accept-encoding:[gzip, deflate] connection:[close] content-length:[88] test_id:[00001] token:[xxxxxxxxxxxxx] user-agent:[vscode-restclient]]" ResponseBody="{\"list\":[{\"id\":\"xxxxrrrx\",\"other\":true},{\"id\":\"oooooooo\",\"other\":false}]}" ResponseHeader="map[Content-Length:[73] time:[2020-01-01]]" Scheme=http Status=200
```

JSON

```json
{
  "Destination": "localhost:8500",
  "Method": "GET",
  "Path": "/",
  "RequestBody": "{\"test\":\"日本語ddd\",\"account\":{\"username\":\"xxxxxaaffaakkkk\",\"password\":\"xxxxxxxxxx\"}}",
  "RequestHeader": {
    "accept-encoding": ["gzip, deflate"],
    "connection": ["close"],
    "content-length": ["88"],
    "test_id": ["00001"],
    "token": ["xxxxxxxxxxxxx"],
    "user-agent": ["vscode-restclient"]
  },
  "ResponseBody": "{\"list\":[{\"id\":\"xxxxrrrx\",\"other\":true},{\"id\":\"oooooooo\",\"other\":false}]}",
  "ResponseHeader": { "Content-Length": ["73"], "time": ["2020-01-01"] },
  "Scheme": "http",
  "Status": 200,
  "level": "info",
  "msg": "HTTP Message:",
  "time": "2020-05-19T10:51:35+09:00"
}
```

## Implementation

### hoverfly

`core/settings.go`

```go
// settings of hoverfly instance
type Configuration struct {
    // ...
    LogHttpRequestResponse bool
    // ...
}

// create a set of default settings
func InitSettings() *Configuration {

    var appConfig Configuration
    // ...
    // BEGIN
    // default＝ do not output HTTP request/response
    appConfig.LogHttpRequestResponse = false
    // END
    // ...
    return &appConfig
}
```

`core/cmd/hoverfly/main.go`

```go
// flags
var (
    // ...
    logHttpRequestResponse  = flag.Bool("log-http", false, "Enable log HTTP request/response")
    // ...
)

func main() {
    hoverfly := hv.NewHoverfly()

    // getting settings
    cfg := hv.InitSettings()
    // ...
    // BEGIN
    cfg.LogHttpRequestResponse = *logHttpRequestResponse
    // END
    // ...
}

```

`core/proxy.go`

```go
func NewWebserverProxy(hoverfly *Hoverfly) *goproxy.ProxyHttpServer {
    // creating proxy
    proxy := goproxy.NewProxyHttpServer()
    proxy.NonproxyHandler = http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // ...
        // BEGIN
        if hoverfly.Cfg.LogHttpRequestResponse {
            // Although `resp` must contains `body`, the http response body's buffer becomes empty after write data, therefore here `body` is used.
            writeRequestResponseIntoLog(r, resp, body)
        }
        // END
        // ...
    })
    // ...
    return proxy
}

// write HTTP request/response into log
func writeRequestResponseIntoLog(request *http.Request, response *http.Response, resp_body string) {
    req_body, err := util.GetRequestBody(request)
    if err != nil {
        req_body = "Unable read request body"
    }

    log.WithFields(log.Fields{
        // "request":
        "Scheme"     : request.URL.Scheme,
        "Destination": request.Host,
        "Path":        request.URL.Path,
        "Query":       request.URL.RawQuery,
        "Method":      request.Method,
        "RequestHeader": request.Header,
        "RequestBody": req_body,

        // "response":
        "Status": response.StatusCode,
        "ResponseHeader": response.Header,
        "ResponseBody": resp_body,

    }).Info("HTTP Message:")
}
```

### hoverctl

`hoverctl/cmd/start.go`

```go
var startCmd = &cobra.Command{
    // ...
    Run: func(cmd *cobra.Command, args []string) {
        checkTargetAndExit(target)
        // ...
        // get flag from command line
        target.LogHttpRequestResponse, _ = cmd.Flags().GetBool("log-http")
        // ...
        err = wrapper.Start(target)
        handleIfError(err)
        // ...
    },
}

func init() {
    RootCmd.AddCommand(startCmd)
    // ...
    startCmd.Flags().Bool("log-http", false, "Enable log HTTP request/response")
}

```

`hoverctl/configuration/target.go`

```go
// add to Target definition
type Target struct {
    // ...
    LogHttpRequestResponse bool   `yaml:",omitempty"`
}
// build command line to launch hoverfly
func (this Target) BuildFlags() Flags {
    flags := Flags{}

    // BEGIN
    if this.LogHttpRequestResponse {
        flags = append(flags, "-log-http")
    }
    // END

    // ...
}
```

## Test (How to test it)

We run all test cases in Hoverfly project so that the compatibility is guaranteed when flag `-log-http` is not used. Then we add `ft_log_http_test.go` to test that making GET/POST request to hoverfly simulation server will write HTTP messages into logs.
