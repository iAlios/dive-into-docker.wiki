在 docker/docker.go 的 `main` 函数来处理 docker 命令的所有操作，具体如下：

    func main() {
    	if reexec.Init() {
    		return
    	}
    	// Set terminal emulation based on platform as required.
    	stdin, stdout, stderr := term.StdStreams()
    	initLogging(stderr)
    	flag.Parse()
    	// FIXME: validate daemon flags here
        
        ...省略部分代码...
        
    	if *flDaemon {
    		if *flHelp {
    			flag.Usage()
        			return
    		}
    		mainDaemon()
    		return
    	}
    }

首先判断 reexec.Init() 方法的返回值，若为真，则直接退出运行，否则的话继续执行。

    # reexec.go 文件中 Init() 函数如下
    func Init() bool {
    	initializer, exists := registeredInitializers[os.Args[0]]
    	if exists {
    		initializer()
    		return true
    	}
    	return false
    }

上述为 ./pkg/reexec/reexec.go 中reexec.Init()的定义，可以发现由于在docker运行之前没有任何的Initializer注册，故该代码段执行的返回值为 false。

继续执行之后，进行控制台的初始化，然后通过调用 flag.Parse() 函数解析命令行中的 flag 参数，如下：

    # 如下为 src/docker/flag.go
    var (
    	flVersion   = flag.Bool([]string{"v", "-version"}, false, "Print version information and quit")
    	flDaemon    = flag.Bool([]string{"d", "-daemon"}, false, "Enable daemon mode")
    	flDebug     = flag.Bool([]string{"D", "-debug"}, false, "Enable debug mode")
    	flLogLevel  = flag.String([]string{"l", "-log-level"}, "info", "Set the logging level")
    	flTls       = flag.Bool([]string{"-tls"}, false, "Use TLS; implied by --tlsverify")
    	flHelp      = flag.Bool([]string{"h", "-help"}, false, "Print usage")
    	flTlsVerify = flag.Bool([]string{"-tlsverify"}, dockerTlsVerify, "Use TLS and verify the remote")
    	// these are initialized in init() below since their default values depend on dockerCertPath which isn't fully initialized until init() runs
    	tlsOptions tlsconfig.Options
    	flTrustKey *string
    	flHosts    []string
    )
    func init() {
    	var placeholderTrustKey string
    	// TODO use flag flag.String([]string{"i", "-identity"}, "", "Path to libtrust key file")
    	flTrustKey = &placeholderTrustKey
    	flag.StringVar(&tlsOptions.CAFile, []string{"-tlscacert"}, filepath.Join(dockerCertPath, defaultCaFile), "Trust certs signed only by this CA")
    	flag.StringVar(&tlsOptions.CertFile, []string{"-tlscert"}, filepath.Join(dockerCertPath, defaultCertFile), "Path to TLS certificate file")
    	flag.StringVar(&tlsOptions.KeyFile, []string{"-tlskey"}, filepath.Join(dockerCertPath, defaultKeyFile), "Path to TLS key file")
    	opts.HostListVar(&flHosts, []string{"H", "-host"}, "Daemon socket(s) to connect to")
    	flag.Usage = func() {
    		fmt.Fprint(os.Stdout, "Usage: docker [OPTIONS] COMMAND [arg...]\n\nA self-sufficient runtime for linux containers.\n\nOptions:\n")
    		flag.CommandLine.SetOutput(os.Stdout)
    		flag.PrintDefaults()
    		help := "\nCommands:\n"
    		sort.Sort(byName(dockerCommands))
    		for _, cmd := range dockerCommands {
    			help += fmt.Sprintf("    %-10.10s%s\n", cmd.name, cmd.description)
    		}
    		help += "\nRun 'docker COMMAND --help' for more information on a command."
    		fmt.Fprintf(os.Stdout, "%s\n", help)
    	}
    }

查看源码可以发现Docker在./docker/flag.go中定义了多个flag参数，并通过init函数进行初始化。在 `main` 函数中调用 `flag.Parse` 主要是调用的 ./pkg/mflag/flag.go 中的 Parse 函数将所有传入的参数解析为一个 FlagSet 对象中存放。

在main函数执行之前，Docker已经定义了诸多flag参数，并对很多flag参数进行初始化。定义的命令行flag参数有：flVersion、flDaemon、flDebug、flSocketGroup、flEnableCors、flTls、flTlsVerify、flCa、flCert、flKey等。

有了以上flag参数解析的相关知识，分析Docker的main函数就变得简单易懂很多。通过总结，首先列出源代码中处理的flag信息以及收集Docker Client的配置信息，然后再一一对此分析：

处理的flag参数有：flVersion、flDebug、flDaemon、flTlsVerify以及flTls；
为Docker Client收集的配置信息有：protoAddrParts(通过flHosts参数获得，作用为提供Docker Client与Server的通信协议以及通信地址)、tlsConfig(通过一系列flag参数获得，如*flTls、*flTlsVerify，作用为提供安全传输层协议的保障)。
随即分析处理这些flag参数信息，以及配置信息。

在flag.Parse()之后的代码如下：

    if *flVersion {
        showVersion()
        return
    }

不难理解的是，当经过解析flag参数后，若flVersion参数为真时，调用showVersion()显示版本信息，并从main函数退出；否则的话，继续往下执行。

      if *flDebug {
        os.Setenv("DEBUG", "1")
      }

若flDebug参数为真的话，通过os包的中Setenv函数创建一个名为DEBUG的系统环境变量，并将其值设为”1”。继续往下执行。

    if len(flHosts) == 0 {
        defaultHost := os.Getenv("DOCKER_HOST")
        if defaultHost == "" || *flDaemon {
          // If we do not have a host, default to unix socket
          defaultHost = fmt.Sprintf("unix://%s", api.DEFAULTUNIXSOCKET)
        }
        if _, err := api.ValidateHost(defaultHost); err != nil {
          log.Fatal(err)
        }
        flHosts = append(flHosts, defaultHost)
      }

以上的源码主要分析内部变量flHosts。flHosts的作用是为Docker Client提供所要连接的host对象，也为Docker Server提供所要监听的对象。

分析过程中，首先判断flHosts变量是否长度为0，若是的话，通过os包获取名为DOCKER_HOST环境变量的值，将其赋值于defaultHost。若defaultHost为空或者flDaemon为真的话，说明目前还没有一个定义的host对象，则将其默认设置为unix socket，值为api.DEFAULTUNIXSOCKET，该常量位于./api/common.go，值为"/var/run/docker.sock"，故defaultHost为”unix:///var/run/docker.sock”。验证该defaultHost的合法性之后，将defaultHost的值追加至flHost的末尾。继续往下执行。

