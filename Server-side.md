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