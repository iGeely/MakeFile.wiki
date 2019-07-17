https://blog.csdn.net/szullc/article/details/85036984

下例中， 总是重新编译（生成） test.txt， 无论它是否已经存在。

file = test.txt

all: generate-a-file

generate-a-file: $(file) 

$(file): **FORCE   **#FORCE表示每次这段都要执行

	@echo "Force to generate a test file for every make ..."

	rm -rf $(file) && echo `date "+%Y-%m-%d %H:%M:%S"` > $(file)
 
FORCE:

.PHONY: FORCE
