# JPS
`jps -lvm` print java process with start parameters

# mat 服务器产出报告的可视化页面
./ParseHeapDump.sh ../dump.hprof org.eclipse.mat.api:suspects org.eclipse.mat.api:overview org.eclipse.mat.api:top_components

# 控制台打印类型对象
jmap -histo:live  | grep "baidu" | head -n 30

# 打印内存扩展信息
pmap -x pid