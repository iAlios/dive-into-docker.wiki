# Docker 指令分析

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

上述内容阐述了 docker 在执行过程中的处理过程。