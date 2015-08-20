In `chrome/messenger/mailWindow1.css` append this code below:

```
/*** xpDefault ***/

/* Move toolbox slightly down. */
#messengerWindow[sizemode="maximized"][tabsintitlebar] #navigation-toolbox {
  margin-top: -8px !important;
}
#messengerWindow[sizemode="normal"][tabsintitlebar] #navigation-toolbox {
  margin-top: 10px !important;
}

/* Adjust toolbox right margin (around the buttonbox). */
#messengerWindow[sizemode="normal"][tabsintitlebar] #navigation-toolbox .titlebar-placeholder {
  display: none;
}

/* Make the folderpane bakcground white */
treechildren {
  background-color: #ffffff;
}

/* Glass effect fixes. */
@media (-moz-windows-theme: aero) {
  /* Fix buttonbox display. */
  @media (-moz-windows-compositor) {
    #messengerWindow:not(:-moz-lwtheme) {
      -moz-appearance: -moz-win-borderless-glass;
    }
	
	#messengerWindow[sizemode="maximized"] #titlebar-buttonbox {
      height: 26px;
      width: 103px;
      margin-right: 3px;
    }
  }
  
  /* Fix toolbars transparency. */
  @media (-moz-windows-compositor) {
    #messengerWindow:not(:-moz-lwtheme)[sizemode="normal"] {
      background-color: transparent;
    }
  }
  
  #tabs-toolbar, #navigation-toolbox {
    background-color: ActiveCaption !important;
  }
  
  #tabs-toolbar:-moz-window-inactive, #navigation-toolbox:-moz-window-inactive {
    background-color: InactiveCaption !important;
  }
}
```