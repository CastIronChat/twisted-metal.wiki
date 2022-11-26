## Architectural

TODO

## Programming

### TODOs

Look, I'm not perfect.  Generally avoid letting TODO comments survive until merging PRs.  If there's work left to do, but out of scope for the current PR, create a Card or Issue.  If appropriate, leave a breadcrumb referencing the Card or Issue in a comment, but only if the work to remediate it is imminent.

### Comparing Boolean values to True or False

```python
# anti-pattern
if isGas == True:
    pass

# instead write
if isGas:
 pass

# anti-pattern
if isSolid == False:
    pass

# instead write
if not isSolid:
    pass
```

### Changing the read-only nature of a Property in a sub-class

E.g.:

```python
class Parent:
    def __init__(self):
        pass

    @property
    def name(self):
        return "Alice"

class Child(Parent):
    def __init__(self):
        self._name = "Alice"

    @property
    def name(self):
        return self.name

    # This is an anti-pattern!  Update the parent to allow this or add a change_name method
    @name.setter
    def name(self, value):
        self.name = value
```