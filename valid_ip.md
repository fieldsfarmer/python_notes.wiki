```python
'''
An IP address is a String in the form "A.B.C.D", where the
values of A, B, C, D range from 0 to 255. Leading zeros are
allowed, but the length cannot be larger then 3.
Valid:
000.12.12.034
121.234.21.12
23.45.12.56

Invalid:
000.12.34.56.78
666.666.12.34
.12.34.56.78
12.23.34.56.
I.am.not.
'''

import re

def isOK(s):
	u = r"^(\d{1,3})\.(\d{1,3})\.(\d{1,3})\.(\d{1,3})$"
	m = re.match(u,s)
	if m:
		m = list(m.groups())
		for i in m:
			if int(i)>255:
				return False
		return True
	return False
def main():
	goods = ['000.12.12.034','121.234.21.12','23.45.12.56']
	for s in goods:
		print(isOK(s))
	print('==========')
	bads = ['000.12.34.56.78','666.666.12.34','.12.34.56.78',
			'12.23.34.56.','I.am.not.']
	for s in bads:
		print(isOK(s))
	
main()
```