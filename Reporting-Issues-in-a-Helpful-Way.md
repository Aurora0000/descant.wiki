# Step 1: Correct Input
Before reporting a bug, make sure you're doing what you're supposed to. Have you:
- Activated your account before posting?
- Been sending *lots* of API requests? (1 every second or more?)
- Inserted the wrong username/password?

If any of the above are or might be yes, check with your forum's administrator before filing a bug.

# Step 2: Give as much context as possible
**Good:**

I tried to create a post containing this:
    
    Hello, world!

    The tags input box recognised the tags I selected, and the topic was `Hello!`. I received an alert box saying    "`Error posting topic!`".

**Bad:**
POST BOX NOT WORKING!!!!!!1

# Step 3: Give information on your browser (and server setup, if applicable)
**Good:**
I'm using PyPy 2.7.3 with commit `abc81d` on an Ubuntu 14.04 server, with SQLite, but I'm receiving an `ImproperlyConfiguredError`, in `settings.py` line 304.

**Bad:**
I'm on a PC.

# Step 4: Post your debug log (usually found by pressing F12)
**Good:**
I'm getting a HTTP 400 error when registering, on the file /api/v0.1/register/.

**Bad:**
Nothing.

# Step 5: Be prepared to provide more information
If you abandon your issue, and more information is needed, it can't be resolved, so please, stick around for at least 2-3 days for your first reply.