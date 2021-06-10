Linux
Lan edited this page 2 days ago · 5 revisions
安装流程
（推荐使用docker安装），有点如下： 一、安全方面，暴露主机端口很危险，docker被入侵不影响主机。 二、docker类似虚拟机，不用在主机安装软件，影响环境，且Bug少，面板自启功能 Docker

1.切换国内安装源(根据需要)
根据具体系统，自行更换源。（可选）
2.输入一键安装脚本
wget -q https://gitee.com/highdimen/js_tool/raw/A1/resource/install_scripts/linux_install_jd.sh -O linux_install_jd.sh && chmod +x linux_install_jd.sh && bash linux_install_jd.sh

根据具体系统，选择！！！ 若提示没有安装wget,则请先安装wget

如有帮助到你，请点亮 star 。
https://github.com/lan-tianxiang/js_tool/wiki