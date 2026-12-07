`curl -sfL https://get.k3s.io | sh -s - --write-kubeconfig-mode 644` - Установите и запустите кластер (флаг --write-kubeconfig-mode 644 нужен, чтобы потом запускать kubectl без sudo):

`sudo systemctl status k3s` - проверка, что служба запустилась
