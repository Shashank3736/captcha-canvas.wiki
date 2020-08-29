# Getting Started

**Index:**
- [Quick Example](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#quick-example)
- [Captcha Generator Constructor](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#captcha-generator-constructor)
- [Customisation](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#customisation)

## Quick Example
```js
//first we need CaptchaGenerator
const { CapchaGenerator } = require("captcha-canvas");
const captcha = new CaptchaGenerator();
captcha.captcha.text; //return captcha text 
captcha.generate(); //return buffer of captcha image
```
**Output:**

![](https://github.com/Shashank3736/captcha-canvas/blob/master/assets/captcha/default.png)
## Captcha Generator Constructor
As we see in [Quick Example](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#quick-example), we need to get CaptchaGenerator constructor in order to create captcha. This constructor also provides us too many [Methods to customize](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#methods).

First we get captcha:
```js
const { CaptchaGenerator } = require("captcha-canvas");
const captcha = new CaptchaGenerator(options) //here options are optional and you can set height and width by using it. {height: 100, width: 300}
```

Now we can use it to run some methods and access [captcha properties](https://github.com/Shashank3736/captcha-canvas/wiki/Getting-Started#list-of-properties)

## Customisation
You can customize every part of the captcha by using the methods. Methods are the way for now to change config. for captcha, decoy, background, and trace line. Check out examples section for all examples.

![](https://github.com/Shashank3736/captcha-canvas/blob/master/assets/captcha/default.png)