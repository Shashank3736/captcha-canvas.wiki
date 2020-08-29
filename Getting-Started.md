# Getting Started

**Index:**
- [Quick Example](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#quick-example)
- [Captcha Generator Constructor](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#captcha-generator-constructor)
- [Customisation](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#customisation)
- [Methods to customise](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#methods)
  - [setDimension](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#setdimension)
  - [setBackground](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#setbackground)
  - [setTrace](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#settrace)
  - [setDecoy](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#setdecoy)
  - [setCaptcha](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#setcaptcha)
- [List of properties](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#list-of-properties)
- [Examples](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#examples)
  - [Default](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#default)
  - [Customised Dimension](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#customised-dimension)
  - [Customised Background](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#customised-background)
  - [Customised Trace Line](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#customised-trace-line)
  - [Customised Decoy](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#customised-decoy)
  - [Customised Captcha](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#customised-captcha)
- [FAQ](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#faq)

## Quick Example
```js
//first we need CaptchaGenerator
const { CapchaGenerator } = require("captcha-canvas");
const captcha = new CaptchaGenerator();
captcha.captcha.text; //return captcha text 
captcha.generate(); //return buffer of captcha image
```
**Output:**

![](https://media.discordapp.net/attachments/715527585995685889/748923668146552903/default.png)
## Captcha Generator Constructor
As we see in [Quick Example](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#quick-example), we need to get CaptchaGenerator constructor in order to create captcha. This constructor also provides us too many [Methods to customise](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#methods).

First we get captcha:
```js
const { CaptchaGenerator } = require("captcha-canvas");
const captcha = new CaptchaGenerator(options) //here options are optional and you can set height and width by using it. {height: 100, width: 300}
```

Now we can use it to run some methods and access [captcha properties](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#list-of-properties)

## Customisation
## Methods
### setDimension
### setBackground
### setTrace
### setDecoy
### setCaptcha
## List of properties
## Examples
### Default
### Customised Dimension
### Customised Background
### Customised Trace Line
### Customised Decoy
### Customised Captcha
## FAQ