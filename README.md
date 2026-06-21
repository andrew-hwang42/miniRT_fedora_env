## Usage

Before running program, allow the root user on your local system to access the X server via

```
	xhost +local:root
```

To run program,

```
	make
```

When you are done testing, do not forget to disable root access via

```
	xhost -local:root
```