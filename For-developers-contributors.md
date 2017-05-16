This doc contains information that can be helpful for developers or contributors that want to hack into server.

To build Centrifugo you should have Go language installed.

Clone https://github.com/centrifugal/centrifugo repo to
your `$GOPATH/src/github.com/centrifugal/centrifugo` folder. And then all you need to build it is:

```
go build
```

– command from `centrifugo` directory. This command will create `centrifugo` binary in the same directory so you can start Centrifugo as described in docs. Centrifugo uses dependency vendoring so you are not required to install any third party packages for successful build.
