This doc contains information that can be helpful for developers or contributors that want to hack into server.

To build Centrifugo you must have Go language installed. You can see which Go version we currently use for release builds in [.travis.yml](https://github.com/centrifugal/centrifugo/blob/master/.travis.yml) file.

Clone this repo to your `$GOPATH/src/github.com/centrifugal/centrifugo` folder. And then all you need to build Centrifugo is:

```
go build
```

– command from `centrifugo` directory. This command will create `centrifugo` binary in the same directory so you can start Centrifugo as described in docs. Centrifugo uses dependency vendoring so you are not required to install any third party package to successfully build it.

We accept pull requests but before starting a hard work consider discussing it in [our Gitter chat](https://gitter.im/centrifugal/centrifugo).
