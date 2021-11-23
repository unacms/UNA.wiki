Streams module allows to create live video stream for a wide audience.

## Configuration

### Streaming section

* **Server Software** - live streaming server, for now only [Nginx](https://github.com/arut/nginx-rtmp-module) and [OvenMediaEngine](https://www.ovenmediaengine.com/ome) are supported
* **Server Hostname** - server hostname without protocol, for example: live.example.com
* **Application Name** - application name defined in your streaming server configuration
* **Sources Pattern** - JSON string with possible sources suitable for [OvenMediaPlayer](https://www.ovenmediaengine.com/ovenplayer), there are the following substitution markers are supported: `{host}`, `{app}`, `{key}`, `{params}`
* **Enable MPEG-DASH streaming** - enable this options if there is MPEG-DASH sources are specified in Sources Pattern
* **Enable HLS streaming** - enable this options if there is HLS sources are specified in Sources Pattern

### OvenMediaEngine

Configuration for [OvenMediaEngine](https://www.ovenmediaengine.com/ome) server.

* **OvenMediaEngine API Key** - base64 string of API key defined in config files
* **OvenMediaEngine API Protocol** - protocol for API requests
* **OvenMediaEngine API Port** - API port defined in config files 
* **OvenMediaEngine Signed Policy Secret Key** - secret key defined in config files, this is optional, but needed to restrict to allow to use streaming server only for users which have permission to stream in UNA

Sample OvenMediaEngine configuration for WebRTC streaming in Server.xml file. If Origin and Edge model is used then specify below configurations for Origin server. 

Enable API Server in `Managers` section:
```xml
<API>
	<Port>${env:OME_API_PORT:8081}</Port>
	<WorkerCount>1</WorkerCount>
</API>
```

Enable WebRTC in `Providers` section:
```xml
<WebRTC>
    <Signalling>
        <Port>${env:OME_SIGNALLING_PORT:3333}</Port>
        <WorkerCount>1</WorkerCount>
        <TLSPort>3334</TLSPort>
    </Signalling>
    <IceCandidates>
        <TcpRelay>${env:OME_TCP_RELAY_ADDRESS:*:3478}</TcpRelay>
        <TcpForce>false</TcpForce>
        <TcpRelayWorkerCount>1</TcpRelayWorkerCount>
        <IceCandidate>${env:OME_ICE_CANDIDATES:*:10006/udp}</IceCandidate>
    </IceCandidates>
</WebRTC>
```

Enable WebRTC in `Publishers` section:
```xml
<WebRTC>
    <Signalling>
        <Port>${env:OME_SIGNALLING_PORT:3333}</Port>
        <WorkerCount>1</WorkerCount>
        <TLSPort>3334</TLSPort>
    </Signalling>
    <IceCandidates>
        <TcpRelay>${env:OME_TCP_RELAY_ADDRESS:*:3478}</TcpRelay>
        <TcpRelayWorkerCount>1</TcpRelayWorkerCount>
        <IceCandidate>${env:OME_ICE_CANDIDATES:*:10006/udp}</IceCandidate>
    </IceCandidates>
</WebRTC>
```

Specify API access token in `Managers` section, base64 string of this key need to be specified in **OvenMediaEngine API Key** setting:
```xml
<API>
	<AccessToken>qwerty123456789_change_to_your_own</AccessToken>
</API>
```

Modern browsers require secure connection for WebRTC, so OvenMediaEngine need to be configured to use secure TLS protocol.
. Specify paths to certificates in `VirtualHost` section:
```xml
<Host>
    <Names>
        <Name>live.example.com</Name>
    </Names>
    <TLS>
        <CertPath>/path_here/live.example.com.cer</CertPath>
        <KeyPath>/path_here/live.example.com.key</KeyPath>
        <ChainCertPath>/path_here/fullchain.cer</ChainCertPath>
    </TLS>
</Host>
```

Enable signed policy by specifying `SecretKey` in `SignedPolicy` section, so special signed policy will be required for broadcasting, for consuming stream no policy is needed according to the configuration below:
```xml
<SignedPolicy>
	<PolicyQueryKeyName>policy</PolicyQueryKeyName>
	<SignatureQueryKeyName>signature</SignatureQueryKeyName>
	<SecretKey>54321ytrewq_change_to_your_own</SecretKey>
	<Enables>
		<Providers>rtmp,webrtc,srt</Providers>
	</Enables>
</SignedPolicy>
```

Specify application name in `Application` section, or leave it as it is, the same app name need to be specified in **Application Name** configuration:
```
<Name>app</Name>
<Type>live</Type>
```

Specify desired output profiles in `VirtualHost > Application > OutputProfiles` section, please note that the following configuration enabled transcoding which require considerable server resources, so probably at least 8 CPU cores are need for the configuration below:
```xml
<OutputProfile>
    <Name>1080p30</Name>
    <OutputStreamName>${OriginStreamName}_1080p30</OutputStreamName>
    <Encodes>
        <Audio><Codec>opus</Codec><Bitrate>128000</Bitrate><Samplerate>48000</Samplerate><Channel>2</Channel></Audio>
        <Video>
            <Codec>h264</Codec>
            <Bitrate>3072000</Bitrate><Framerate>30</Framerate>
            <Width>1920</Width><Height>1080</Height>
        </Video>
    </Encodes>
</OutputProfile>
<OutputProfile>
    <Name>720p30</Name>
    <OutputStreamName>${OriginStreamName}_720p30</OutputStreamName>
    <Encodes>
        <Audio><Codec>opus</Codec><Bitrate>128000</Bitrate><Samplerate>48000</Samplerate><Channel>2</Channel></Audio>
        <Video>
            <Codec>h264</Codec>
            <Bitrate>1536000</Bitrate><Framerate>30</Framerate>
            <Width>1280</Width><Height>720</Height>
        </Video>
    </Encodes>
</OutputProfile>
```

You can disable transcoding and bypass input stream as it is, but it maybe some clients will experience problems with supported formats and result maybe inconsistent, but in this case much slower streaming server can be used:
```xml
<OutputProfile>
    <Name>bypass_stream</Name>
    <OutputStreamName>${OriginStreamName}</OutputStreamName>
    <Encodes>
        <Audio><Bypass>true</Bypass></Audio>
        <Video><Bypass>true</Bypass></Video>
    </Encodes>
</OutputProfile>
```

Enable WebRTC in `VirtualHost > Application > Providers` section:
```xml
<WebRTC />
```

Enable WebRTC in `VirtualHost > Application > Publishers` section:
```xml
<WebRTC>
    <Timeout>30000</Timeout>
    <Rtx>false</Rtx>
    <Ulpfec>false</Ulpfec>
</WebRTC>
```

**Sources pattern** for above configuration with transcoding would be the following:
```js
[
    {
        type: "webrtc",
        file: "wss://{host}:3334/{app}/{key}_1080p30{params}",
        label: "1080p30"
    },
    {
        type: "webrtc",
        file: "wss://{host}:3334/{app}/{key}_720p30{params}",
        label: "720p30"
    }
]
```

**Sources pattern** for above configuration with bypass stream:
```js
[
    {
        type: "webrtc",
        file: "wss://{host}:3334/{app}/{key}{params}",
        label: "bypass_stream"
    }
]
```


### NGINX

Configuration for [NGINX RTMP module](https://github.com/arut/nginx-rtmp-module)

* **NGINX Stats URL** - URL to get statistics about current streaming such as number of viewers

Sample NGINX configuration:
```

```
