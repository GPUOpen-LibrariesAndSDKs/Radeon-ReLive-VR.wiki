Starting with Adrenalin 2020 Edition driver, ReLive VR supports foveated scaling, which allows to reduce latency without sacrificing image quality. This feature is enabled by default in [Adrenalin 19.12.2](https://drivers.amd.com/drivers/win10-radeon-software-adrenalin-2020-edition-19.12.2-dec10.exe) and is compatible with the following versions of the client app:
- Oculus (Quest, Go, Gear VR) version 1.0.19 or newer
- HTC Vive Focus/Focus Plus version 1.0.12 or newer

Older versions of the client app do not support this feature and will fall back to linear scaling. 

This feature can be turned on or off using the `NonLinearScale` parameter in the `Display` section of the settings.json file. Render and encoder resolutions also need to be adjusted for best results.

It works by rendering the image at a higher resolution and non-linearly scaling it down to a lower resolution before sending it across the network, preserving more pixels in the center of the frame, while reducing resolution at the periphery of the field of view.

For Radeon 5700 cards the following settings are recommended:
`"Display" : 
{
        "NonLinearScale" : true,
	"EncoderResolution" : 
	{
		"height" : 1600,
		"width" : 1600
	},
	"EyeResolution" : 
	{
		"height" : 1920,
		"width" : 1920
	},
}`

For Radeon Vega 64, Radeon Vega 56, Radeon VII, Radeon Pro WX9100 and Radeon Pro 8200 cards the following settings are recommended:
`"Display" : 
{
        "NonLinearScale" : true,
	"EncoderResolution" : 
	{
		"height" : 1280,
		"width" : 1280
	},
	"EyeResolution" : 
	{
		"height" : 1600,
		"width" : 1600
	},
}`

For Radeon RX590/580/570/480/470 cards the following settings are recommended:
`"Display" : 
{
        "NonLinearScale" : true,
	"EncoderResolution" : 
	{
		"height" : 1280,
		"width" : 1280
	},
	"EyeResolution" : 
	{
		"height" : 1440,
		"width" : 1440
	},
}`

Please feel free to experiment with various resolutions to tune ReLive VR to your liking. It is important to note that `EyeResolution` should be higher than `EncoderResolution` in order for this feature to work properly.