# 不知道是不是我的原因，执行命令：catkin build mav_voxblox_planning，会报错：voxblox_rrt_planner相关的，
## 修改CMakeList.txt:
### 发现它里面只引用了ompl的lib库，没有include库**，添加下面的代码：
`include_directories(
	include
	${catkin_INCLUDe_DIRS}
	${OMPL_INCLUDE_DIRS}
)
`

