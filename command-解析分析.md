以常见的 `docker version` 来作为例子进行解读，其实现如下：

    func (cli *DockerCli) CmdVersion(args ...string) error {
    	cmd := cli.Subcmd("version", "", "Show the Docker version information.", true)
    	cmd.Require(flag.Exact, 0)
    
    	cmd.ParseFlags(args, true)
    
    	if dockerversion.VERSION != "" {
    		fmt.Fprintf(cli.out, "Client version: %s\n", dockerversion.VERSION)
    	}
    	fmt.Fprintf(cli.out, "Client API version: %s\n", api.APIVERSION)
    	fmt.Fprintf(cli.out, "Go version (client): %s\n", runtime.Version())
    	if dockerversion.GITCOMMIT != "" {
    		fmt.Fprintf(cli.out, "Git commit (client): %s\n", dockerversion.GITCOMMIT)
    	}
    	fmt.Fprintf(cli.out, "OS/Arch (client): %s/%s\n", runtime.GOOS, runtime.GOARCH)
    	if utils.ExperimentalBuild() {
    		fmt.Fprintf(cli.out, "Experimental (client): true\n")
    	}
    
    	stream, _, err := cli.call("GET", "/version", nil, nil)
    	if err != nil {
    		return err
    	}
    
    	var v types.Version
    	if err := json.NewDecoder(stream).Decode(&v); err != nil {
    		fmt.Fprintf(cli.err, "Error reading remote version: %s\n", err)
    		return err
    	}
    
    	fmt.Fprintf(cli.out, "Server version: %s\n", v.Version)
    	if v.ApiVersion != "" {
    		fmt.Fprintf(cli.out, "Server API version: %s\n", v.ApiVersion)
    	}
    	fmt.Fprintf(cli.out, "Go version (server): %s\n", v.GoVersion)
    	fmt.Fprintf(cli.out, "Git commit (server): %s\n", v.GitCommit)
    	fmt.Fprintf(cli.out, "OS/Arch (server): %s/%s\n", v.Os, v.Arch)
    	if v.Experimental {
    		fmt.Fprintf(cli.out, "Experimental (server): true\n")
    	}
    	return nil
    }
