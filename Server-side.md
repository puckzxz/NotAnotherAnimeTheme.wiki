## Unread server styles

> Working on 30/03/19

| DEFAULT| DOT LEFT | DOT RIGHT |
|:------------- |:-------------|:-------------|
| ![](https://cdn.discordapp.com/attachments/561643211714723840/561645980316073984/unknown.png)       | ![](https://cdn.discordapp.com/attachments/561643211714723840/561646347435114509/unknown.png) | ![](https://cdn.discordapp.com/attachments/561643211714723840/561646774343827477/unknown.png) |

```css
/* DOT LEFT */
.selected-nT-gM3:before, .unread-2OHH1w:before {
    border-radius: 50%;
    content: " ";
    height: 12px;
    width: 12px;
    position: absolute;
    margin-top: 0;
    top: 0;
    left: 0;
    z-index: 1;
}
``` 
```css
/* DOT RIGHT */
.selected-nT-gM3:before, .unread-2OHH1w:before {
    border-radius: 50%;
    content: " ";
    height: 12px;
    width: 12px;
    position: absolute;
    margin-top: 0;
    top: 0;
    left: auto;
    right: 0;
    z-index: 1;
}
```

## Unread server animations

> Working on 30/03/19

| DEFAULT| BOUNCE | PULSE | SHAKE |
|:------------- |:-------------|:-------------|:-------------|
| ![](https://cdn.discordapp.com/attachments/561643211714723840/561652488252424212/rainbow.gif)       | ![](https://cdn.discordapp.com/attachments/561643211714723840/561651861342650369/bounce.gif) | ![](https://cdn.discordapp.com/attachments/561643211714723840/561652834605727764/pulse.gif) | ![](https://cdn.discordapp.com/attachments/561643211714723840/561653050708590593/shake.gif) |

```css
/* some posibilities */
.theme-dark .unread-2OHH1w:before {
  animation: rainbow/bounce/pulse/shake 1s/2s/3s linear infinite;
}
```
### Bounce

```css
/* RECOMMENDED: 2s animation*/
.theme-dark .unread-2OHH1w:before {
  animation: bounce 2s linear infinite !important;
}
```

```css
/* BOUNCE EFFECT */
@keyframes bounce {
  from,
  20%,
  53%,
  80%,
  to {
    -webkit-animation-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    animation-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0);
  }

  40%,
  43% {
    -webkit-animation-timing-function: cubic-bezier(0.755, 0.05, 0.855, 0.06);
    animation-timing-function: cubic-bezier(0.755, 0.05, 0.855, 0.06);
    -webkit-transform: translate3d(0, -5px, 0);
    transform: translate3d(0, -5px, 0);
  }

  70% {
    -webkit-animation-timing-function: cubic-bezier(0.755, 0.05, 0.855, 0.06);
    animation-timing-function: cubic-bezier(0.755, 0.05, 0.855, 0.06);
    -webkit-transform: translate3d(0, -3px, 0);
    transform: translate3d(0, -3px, 0);
  }

  90% {
    -webkit-transform: translate3d(0, -1px, 0);
    transform: translate3d(0, -1px, 0);
  }
}
```

### Pulse

```css
/* RECOMMENDED: 1s animation*/
.theme-dark .unread-2OHH1w:before {
  animation: pulse 1s linear infinite !important;
}
```

```css
/* PULSE EFFECT */
@keyframes pulse {
  from {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1);
  }

  50% {
    -webkit-transform: scale3d(1.2, 1.2, 1.2);
    transform: scale3d(1.2, 1.2, 1.2);
  }

  to {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1);
  }
}
```

### Pulse

```css
/* RECOMMENDED: 2s animation*/
.theme-dark .unread-2OHH1w:before {
  animation: shake 2s linear infinite !important;
}
```

```css
/* SHAKE EFFECT */
@keyframes shake {
  from,
  to {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0);
  }

  10%,
  30%,
  50%,
  70%,
  90% {
    -webkit-transform: translate3d(-2px, 0, 0);
    transform: translate3d(-2px, 0, 0);
  }

  20%,
  40%,
  60%,
  80% {
    -webkit-transform: translate3d(2px, 0, 0);
    transform: translate3d(2px, 0, 0);
  }
}
```