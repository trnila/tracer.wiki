# Examples
## Backtrace
```sh
tracer -b ./examples/backtrace/read_write_backtrace
```
![](examples/backtrace-sm.gif)

## Mmap (experimental)
```
tracer  --trace-mmap --save-mmap ./examples/mmap/mmap_changes
```
![](examples/mmap-sm.gif)

## Shell
```sh
tracer --shell-enable ./examples/mmap/mmap_track
```

```python
# tracer.conf.py in current working directory
def shell_filter(syscall):
    if syscall.success:
		if syscall.name == 'open' and syscall.arguments[0].text == "/tmp/file":
			return True
		if syscall.name == 'write' and syscall.arguments[0].value == 1: # break at writes to stdout
			return True
	return False

```


![](examples/shell-sm.gif)
