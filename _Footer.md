# 软件安装
```R
library(devtools) 
install_github("yuezhengfu/CNPS.cycle")
```
# 加载包和数据
```R
#加载包
library(CNPS.cycle)
#导入内置数据
#含样品丰度信息的KEGG功能注释结果，行名为Entry号，最后一列为Description
data(ko)
#样品分组文件
data(group)
#KEGG功能基因分组文件,包括GeneID、Entry和Pathway等信息
data(Gene)
#物种注释结果，包括GeneID和Taxonomy等信息
data(tax)
#GeneID在各样品中的丰度结果
data(abundance)
```

