# 5.5 xpad安装
	git clone https://github.com/DearMrDerek/xpad.git /usr/src/xpad-0.4
	sudo dkms install -m xpad -v 0.4
	sudo modprobe xpad
	lsmod | grep xpad
	
	出现下面的显示，表示正常：
	xpad                   45056  0
