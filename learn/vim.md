# insert mode
- ### past from register directly
	```
	<C-r>[register]
	example
	<C-r>a or <C-r>0
	``` 
- ### delete 
	- backward
	- C-w delete backward a word

# Visual Mode

## toggle free end.
Free end is the end that expand to. type **o** to toggle it

### using search in visual mode will make search expand from current position to first match.

# command line

- ### move or copy line
	- :t copy line :[range]t{addres}
	- :m move line :[range]m{address}
- q: open history of command line
- ! will run command from shell

# motion
## motion command with text object.  
text between pair is text object, pair including () {} [] ''  "" <> t **t stand for html tag** 
**operator** text object is way vim do quick operation on selected text.
like ci" ci> **if multiple text ojbect** match. then closest applied.
### i[char] search inside 'char' but not include
### a[char] all inside 'char' and include 'char' both end.

### % this command find first matching closing character.  and toggle between open/closing character.

## text objects
