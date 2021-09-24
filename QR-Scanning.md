# PWA scanning QR!
**This PWA will be able to scan QR from the requested website if this app was not installed on the same device the website requested from.**

We will be using this plugin from [CodeSandbox](https://codesandbox.io/s/qr-code-scanner-ilrm9?file=/src/qrCodeScanner.js) <br>
It has a bunch of callbacks, we will try to get what we wanted from it.

```js
qrcode.callback = res => {
  if (res) {
    outputData.innerText = res;
    scanning = false;

    video.srcObject.getTracks().forEach(track => {
      track.stop();
    });

    qrResult.hidden = false;
    canvasElement.hidden = true;
    btnScanQR.hidden = false;
  }
};

```

- The variable `res` holds the data we get from scanning. This res data is sent to the Fire servers to get the Token id
- For compatibility reasons, the author also tells us to use this in the `getUserMedia` in the `navigator.mediaDevices` in the `button.click()` callback
``` js
video.setAttribute("playsinline", true); // required to tell iOS safari we don't want fullscreen
```
