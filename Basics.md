# API Basics
## Sending Requests
API Request are made over websockets, when structing your socket message be sure your request looks similar to this

some API request require arguments and for those, `args` must be an array of any data type.

```typescript
function sendCommand(sock: WebSocket, action, args?) {
    var packet: any = {
        endpoint: action,
        apiKey: config.key,
        syncKey: "anything" //will be returned exactly as sent, for request/response pairing
    }
    if (args) {
        if (args instanceof Array) {
            packet.args = args
        }
        else {
            packet.args = [args]
        }
    }
    try {
        sock.send(JSON.stringify(packet));
    } catch (exception) {
        console.log(exception);
    }
}
```
### API Keys
API keys are mandatory for Ulterius due to the fact it provides access to remote machines.

If you have not set an API key in the settings file, one will be generated for you when you connect to the server the first time.

The JSON results will return as such

```json
{"keyGenerated":true,"key":"TPg36sp0bY3jdMVlqmq0gOBIXZDtBkgk9SU"}
```

You can make a new key using this endpoint.

### generatenewkey

**Usage:** Generates a new API key for the user
**Required Fields:** apiKey 

```json
{"keyGenerated":true,"key":"TPg36sp0bY3jdMVlqmq0gOBIXZDtBkgk9SU"}
```

## Core Endpoints

### requestProcessInformation

**Usage:** This will return data similar to Task Manager such as process ram usage, processId, path, the process icon, etc.
**Required Fields:** apiKey

```typescript
//returns an array of objects that look like this.
declare interface TaskInfo {
    id: number,
    path: string,
    icon: string,
    name: string,
    cpuUsage: number,
    ramUsage: number,
    threads: number,
    handles: number,
    ioWriteOperationsPerSec: number,
    ioReadOperationsPerSec: number
}
```

```json
{"id":0,"path":"null","icon":"null","name":"_Total","cpuUsage":100,"ramUsage":3877462016,"threads":2428,"handles":91196,"ioWriteOperationsPerSec":191,"ioReadOperationsPerSec":5731}
```


### requestSystemInformation

**Usage:** This endpoint will return all of the available data of your system such as CPU/Disk/Memory usage, each cores usage is listed in order from 0 to maxCores.
**Required Fields:** apiKey

```typescript
interface SystemInfo {
    cpuUsage: number[],
    cpuTemps: number[],
    totalMemory: number,
    availableMemory: number,
    usedMemory: number,
    runningProceses: number,
    upTime: number,
    runningAsAdmin: boolean,
    drives: DriveInfo[],
    motherBoard: string,
    cdRom: string,
    biosInfo: {
        biosManufacturer: string,
        biosSerial: string,
        biosCaption: string
    },
    networkInfo: {
        totalNetworkInterfaces: number,
        networkInterfaces: NetInterfaceInfo[],
        totalBytesReceived: number,
        totalBytesSent: number
    }
}

interface DriveInfo {
    Name: string,
    TotalSize: number,
    FreeSpace: number,
    IsReady: boolean,
    VolumeLabel: string,
    DriveFormat: string,
    DriveType: string,
    RootDirectory: string,
    Model: string
}

interface NetInterfaceInfo {
    Id: string,
    Name: string,
    Description: string,
    NetworkInterfaceType: number,
    OperationalStatus: number,
    Speed: number,
    IsReceiveOnly: boolean,
    SupportsMulticast: boolean
}


```

```json
{"cpuUsage":[9.481993,6.41368246,6.30547667,0.09315314],"totalMemory":17126731776,"availableMemory":10091393024,"usedMemory":7035338752,"runningProceses":147,"upTime":294606218,"runningAsAdmin":true,"drives":[{"Name":"C:\\","TotalSize":119007080448,"FreeSpace":1019727872,"IsReady":true,"VolumeLabel":"","DriveFormat":"NTFS","DriveType":"Fixed","RootDirectory":"C:\\"},{"Name":"D:\\","TotalSize":1000202039296,"FreeSpace":269072261120,"IsReady":true,"VolumeLabel":"Storage","DriveFormat":"NTFS","DriveType":"Fixed","RootDirectory":"D:\\"}]}
```

### requestCpuInformation

**Usage:** This will return all available data on your CPU. 
**Required Fields:** apiKey
```typescript
interface CpuInfo {
    cpuName: string,
    id: string,
    socket: string,
    description: string,
    addressWidth: number,
    dataWidth: number,
    speedMhz: number,
    busSpeedMhz: number,
    l2Cache: number,
    l3Cache: number,
    cores: number,
    threads: number,
    architecture: string,
    currentClockSpeed: number, //in mhz
    currentVoltage: number
}
```


```json
{"cpuName":"Intel® Core™ i5-4690K CPU @ 3.50GHz","id":"BFEBFBFF000306C3","socket":"SOCKET 0","description":"Intel64 Family 6 Model 60 Stepping 3","addressWidth":64,"dataWidth":64,"speedMhz":3501,"busSpeedMhz":100,"l2Cache":1048576,"l3Cache":6291456,"cores":4,"threads":4,"architecture":"x64"}
```

### requestOsInformation

**Usage:** This will return all available data on your operating system.
**Required Fields:** apiKey

```json
{"name":"Microsoft Windows 10 Home","version":"10.0.10586","maxProcessCount":4294967295,"maxProcessRam":137438953344,"architecture":"64-bit","serialNumber":"00326-10000-00000-AA722","build":"10586"}
```

### requestNetworkInformation

**Usage:** This endpoint will return all of the available data of your network, as such. Be aware the first time this is called it will resolve IPs which is very slow, after that DNS results are cached.
Disabling network resolving to speed this call up for its first run. If you do not it will resolve the host names of each device. It will cache them after.
**Required Fields:** apiKey

```json
{"publicIp":"*****","networkDevices":[{"name":"My-pc","ip":"192.168.1.2","macAddress":"*"},{"name":"null","ip":"192.168.1.1","macAddress":"*"},{"name":"null","ip":"192.168.1.3","macAddress":"*"},{"name":"mediapc","ip":"192.168.1.8","macAddress":"*"},{"name":"null","ip":"192.168.45.254","macAddress":"*"},{"name":"null","ip":"192.168.218.254","macAddress":"*"}],"macAddress":"*","internalIp":"192.168.1.2"}
```

### startProcess

**Usage:** This endpoint will start a process on your remote machine. Your argument can either be a full path or something relative such as "explorer"
**Required Fields:** apiKey, args

```json
{"processStarted":true}
```

### killProcess

**Usage:** This endpoint kills a process on your remote machine via its process id, your argument is the processId.
**Required Fields:** apiKey, args

```json
{"processStarted":true}
```

### getwindowsdata

**Usage:** Returns data from the windows machine such as the Username and avatar.
**Required Fields:** apiKey 

```typescript
interface UserInfo {
    avatar: string, //base64 string of user profile image, 512x512
    username: string
}
```

```json
{"avatar":"base64String","username":"Andrew"}
```
### verifypassword

**Usage:** Allows you to verify a windows password to a user provided string. 
**Required Fields:** apiKey, args 

```json
{
  "validLogin": true,
  "message": "Login was successful"
}
```

### checkforupdate

**Usage:** Allows you to see if an update is available. And if so provides a link to that update.
**Required Fields:** apiKey

```json
{
  "update": false,
  "message": "You have the latest version."
}
```

### getactivewindowssnapshots

**Usage:** Get snapshots of all the open windows on the remote machine. 
**Required Fields:** apiKey 

No idea what this one actually returns since this json snippet is totally malformed and I have never used this endpoint. Try it yourself and tell me.
```json
windowTitle, base64Data
```