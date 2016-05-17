#### Troubleshooting

##### Enable service logging

If you have any issues running the application as a service/daemon you can add some debug information by changing the `files/jsw/wrapper.conf` file:

In order to see some additional details of what is going on behind the scenes when pressing the service/daemon interaction buttons you should turn this line:

```
##include.debug
```

into:

```
#include.debug
```

In order to see more details in the `files/jsw/wrapper.log` file you can turn this line:

```
wrapper.logfile.loglevel=FATAL
```

into:

```
wrapper.logfile.loglevel=DEBUG
```

##### Issues with Java executable path

If the Java executable is not in your path you can either add it or update the following line in the `files/jsw/wrapper.conf` file to reflect the absolute or relative path (relative to the location of the `IPMonitor.jar` file) to the Java executable of the Java Virtual Machine you want to use:

```
wrapper.java.command=java
```

##### Faking an IP change

IP Monitor expects the input of an URL to get a file and parse it looking for an IP address. However, this URL does not need to be strictly going through the HTTP protocol. This URL could point to your own local filesystem. That way you can create a file with an IP address, fetch the IP address from the file, manually edit the file and change the IP address in it and then fetch the IP address again. This will be processed as any IP change.

In order to use the local filesystem just point to the appropriate file in the **Checking URL** field in the **Options->Monitor** menu. The syntax of the URL to use depends on the operative system. For example, to access the `ip.txt` file you should use the following syntax:

 *  If using Linux/Mac input:

    ```
    file:///path-to-your-file/ip.txt
    ```

 *  If using Windows input:

    ```
    file:///C:/path-to-your-file/ip.txt
    ```
