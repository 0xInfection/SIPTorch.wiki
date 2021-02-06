SIPTorch has a very modular interface which helps anyone to easily extend the usability of this toolkit by adding new modules/plugins.

### Writing plugins
Writing a new plugin requires a basic understanding of how a SIP message is crafted within SIPTorch and how you can dissect the message to modify the SIP message.

Below is an example of a [plugin](https://github.com/0xInfection/SIPTorch/blob/master/modules/backcomp/inv2543.py):

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

#-:-:-:-:-:-:-::-:-:#
#     SIP Torch     #
#-:-:-:-:-:-:-::-:-:#

# Author: 0xInfection
# This module requires SIPTorch
# https://github.com/0xInfection/SIPTorch

import logging
from core.plugrun import runPlugin
from core.requester import buildreq
from core.requester.parser import parseSIPMessage, concatMethodxHeaders
from mutators.replparam import rmallParam, rmspcParam

module_info = {
    'category'  :   'Backward Compatability Tests',
    'test'      :   'INVITE With RFC 2543 Syntax Support',
    'id'        :   'inv2543'
}

def inv2543():
    '''
    INVITE With RFC 2543 Syntax Support
    This is a legal message per RFC 2543 (and several bis versions) that
    should be accepted by RFC 3261 elements that want to maintain
    backwards compatibility.
    '''
    # The logging functionality
    log = logging.getLogger('inv2543')
    log.info('Testing module: %s' % module_info['test'])
    # Lets prepare a SIP message first
    # This will return a simple SIP INVITE message
    msg = buildreq.makeRequest('INVITE')
    # Getting components of the SIP message
    # `mline` is a simple string - the method line
    # `head` is a dict - of SIP headers
    # `body` is a string - of the INVITE message body
    mline, head, body = parseSIPMessage(msg)
    # Tweak 1: Remove branch parameter from Via
    head['Via'] = rmallParam(head['Via'])
    # Tweak 2: Remove from tag
    head['From'] = rmspcParam(head['From'], 
        param='tag').replace('>', '') + ';user=phone>'
    # Tweak 3: Lets remove the following headers since 
    # we need to support backwards compatibility and the
    # earlier RFC doesn't support these headers
    rmhead = (  
        'Allow', 
        'Contact', 
        'Max-Forwards', 
        'Content-Length'
    )
    for x in rmhead:
        head.pop(x, None)
    # Forming the request message back up
    # This function can craft back a SIP message from
    # the method line, header dict and body
    mg = concatMethodxHeaders(mline, head, body=body)
    return mg

def run():
    '''
    Run this module by sending the actual request
    '''
    log = logging.getLogger('run')
    if runPlugin(inv2543(), minfo=module_info):
        log.info('Module %s completed' % module_info['test'])
```

Lets see what we are doing in this plugin:
- Initially, we are defining the shebang, author and a few imports.
- `module_info` is a MUST have variable that defines what the plugin is for:
    - `category` - Should be any one of the already 5 categories. If you're adding a new category, create a new directory under the `modules/` folder and put your folder name to the [`searchpath` here](https://github.com/0xInfection/SIPTorch/blob/master/core/plugrun.py#L105). Also don't forget to add your new category [here](https://github.com/0xInfection/SIPTorch/blob/master/core/plugrun.py#L78).
    - `test` - Specifies the name of the module test (what it does). 
    - `id` - A short ID value of the plugin.
- After initializing the logger module, we get a INVITE SIP message from the `buildreq.makeRequest()` function.
- Then we quickly parse the INVITE message into 3 components, the method line, headers and body.
- The next few lines involve modifying the SIP message for that specific test (in this case pruning and removing some headers) for backwards compatibity.
- Finally we reconstruct the tampered message components using the `concatMethodxHeaders()` function and then return it.

The next part, the `run()` function is the actual deal which gets called.
- The `runPlugin()` accepts a SIP message to send to the server along with the `module_info`. It returns a boolean answer.

### Important APIs
The following APIs are exposed for plugins:
- [`makeRequest()`](https://github.com/0xInfection/SIPTorch/blob/cb956ba7e7f6ce6aad697ba2cfe2b3ec7eca1d5a/core/requester/buildreq.py#L19): Builds up a custom SIP message with the method name supplied as the parameter and returns the SIP message.
- [`parseSIPMessage()`](https://github.com/0xInfection/SIPTorch/blob/cb956ba7e7f6ce6aad697ba2cfe2b3ec7eca1d5a/core/requester/parser.py#L44): Takes in a SIP message and parses it to return 3 things:
    - method line - type `str`
    - headers - type `dict`
    - body - type `str`
- [`concatMethodxHeaders()`](https://github.com/0xInfection/SIPTorch/blob/cb956ba7e7f6ce6aad697ba2cfe2b3ec7eca1d5a/core/requester/parser.py#L29): Takes in and concats all 3 components, viz. method line, headers and body into one single SIP message with all proper CRLF sequences.
- [`runPlugin()`](https://github.com/0xInfection/SIPTorch/blob/cb956ba7e7f6ce6aad697ba2cfe2b3ec7eca1d5a/core/plugrun.py#L24): Accepts a SIP message and sends it to the target, and does all other jobs too.
- [`Mutator plugins`](https://github.com/0xInfection/SIPTorch/tree/master/mutators): This folder contains a bunch of mutator/tamper scripts that might assist you in your SIP message transforming process.

### Points to Note
- The `run()` function is mandatory for a plugin to run. You can name your message crafting function anything, however that SIP message should be passed to the `runPlugin()` function.
- It is recommended that you use the [`logging`](https://docs.python.org/3/library/logging.html) library for logging things down. 
- Make sure that the index is always built after you add a new module. Its good practice to maintain an updated list of modules within the `modules.json` file.
- It is recommended that you should document what the module does in the function docstring. That helps in keeping things relevant on what a specific module is trying to do.