1. make: *** No rule to make target 'cpf_body.v', needed by '/proj/vmt_dev_2/shaojie/gfxip_gfx9_main_Mar19/out/linux_2.6.32_64.VCS/renoir/library/gc-renoir/tmp/src/rtl/cp/cpf/cpf_proxy.txt'.  Stop.
通常是所依赖的 **文件不存在** 。

2. Makefile:4: recipe for target 'all' failed
   通常是执行其他命令时出了错。要看调用子程序的返回值。 如：
makefile:
all: tt
    ./test.pl
    #echo 'hello'; cp ~/hello.v .
==
test.pl :
#!/bin/env perl
print "hello perl\n";
exit(1);

