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

查看源码可以发现Docker在./docker/flag.go中定义了多个flag参数，并通过init函数进行初始化。