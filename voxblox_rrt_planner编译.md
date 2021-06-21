**修改CMakeList.txt:
发现它里面只引用了ompl的lib库，没有include库**：
include_directories(
	include
	${catkin_INCLUDe_DIRS}
	${OMPL_INCLUDE_DIRS}
)
