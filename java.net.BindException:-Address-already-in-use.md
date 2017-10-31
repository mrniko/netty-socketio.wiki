If you encounter such error when your _netty-socketio_ server stops and starts, you need to set the _reuseAddress_ option:

    Configuration configuration = new Configuration();
    SocketConfig socketConfig = configuration.getSocketConfig();
    socketConfig.setReuseAddress(true);
