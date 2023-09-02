**Usage**  
`[Af2Microphone get[:index]]`

**Parameters**  
`index` - An optional zero-based integer that specifies which microphone to get, as determined from the array returned by `[Af2Microphone names]`. To get the default microphone (which is recommended for most applications), omit this parameter.

**Returns**  
If `index` is not specified, this method returns a reference to the default microphone or, if it is not available, to the first available microphone. If no microphones are available or installed, the method returns `nil`. If `index` is specified, this method returns a reference to the requested microphone, or `nil` if it is not available.

**Description**  
Method; returns a reference to a Af2Microphone object for capturing audio. To actually begin capturing the audio, you must attach the Af2Microphone object to a Af2NetStream object. The Af2NetStream object is available only with the server. Unlike objects that you create using the `new` constructor, multiple calls to `[Af2Microphone get]` reference the same microphone. Thus, if your script contains the lines
`mic1 = [Af2Microphone get]` and `mic2 = [Af2Microphone get]`, both `mic1` and `mic2` reference the same (default) microphone. In general, you shouldn’t pass a value for `index`; simply use `[Af2Microphone get]` to return a reference to the default microphone. When a client tries to access the microphone returned by `[Af2Microphone get]` — for example, when you issue `[Af2NetStream attachAudio]` the system displays a Privacy dialog box that lets the user choose whether to allow or deny access to the microphone. To determine whether any microphones are installed, use `[[Af2Microphone names] count]`. To display the Af2Microphone Settings panel, which lets the user choose the microphone to be referenced by `[Af2Microphone get]`, use `[Af2System showSettings:2]`.

**Example**  
The following example lets the user specify the default microphone.

`[Af2System showSettings:2];`  
`myMic = [Af2Microphone get];`

**See also**  
[[Af2Microphone index]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Microphone.index), [[Af2Microphone names]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Microphone.names), [[Af2NetStream attachAudio]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.attachAudio)
