sh-4.2$ showmount -e nprdnfs01.ad.caixa | grep -iE 'sitch|sisib'
^C
^C
^C
^C

^C



-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get nodes -o wide
NAME                       STATUS    ROLES        AGE       VERSION           INTERNAL-IP      EXTERNAL-IP   OS-IMAGE                        KERNEL-VERSION           CONTAINER-RUNTIME
ceadecldlx001.nprd.caixa   Ready     monitoring   555d      v1.25.8+27e744f   10.116.208.19    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx003.nprd.caixa   Ready     monitoring   687d      v1.25.8+27e744f   10.116.208.21    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx004.nprd.caixa   Ready     master       516d      v1.25.8+27e744f   10.116.208.23    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx005.nprd.caixa   Ready     master       4y44d     v1.25.8+27e744f   10.116.208.24    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx006.nprd.caixa   Ready     master       4y44d     v1.25.8+27e744f   10.116.208.25    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx007.nprd.caixa   Ready     infra        3y218d    v1.25.8+27e744f   10.116.208.26    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx008.nprd.caixa   Ready     infra        3y5d      v1.25.8+27e744f   10.116.208.27    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx009.nprd.caixa   Ready     infra        3y245d    v1.25.8+27e744f   10.116.208.28    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx010.nprd.caixa   Ready     infra        4y44d     v1.25.8+27e744f   10.116.208.29    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx011.nprd.caixa   Ready     storage      573d      v1.25.8+27e744f   10.116.208.30    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx012.nprd.caixa   Ready     storage      573d      v1.25.8+27e744f   10.116.208.31    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx013.nprd.caixa   Ready     storage      573d      v1.25.8+27e744f   10.116.208.32    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx014.nprd.caixa   Ready     bigdata      4y44d     v1.25.8+27e744f   10.116.208.33    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx015.nprd.caixa   Ready     bigdata      4y44d     v1.25.8+27e744f   10.116.208.34    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx016.nprd.caixa   Ready     bigdata      4y40d     v1.25.8+27e744f   10.116.208.35    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx017.nprd.caixa   Ready     bigdata      4y40d     v1.25.8+27e744f   10.116.208.36    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx019.nprd.caixa   Ready     worker       4y40d     v1.25.8+27e744f   10.116.208.39    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx020.nprd.caixa   Ready     worker       3y268d    v1.25.8+27e744f   10.116.208.40    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx021.nprd.caixa   Ready     worker       3y245d    v1.25.8+27e744f   10.116.208.41    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx022.nprd.caixa   Ready     worker       3y245d    v1.25.8+27e744f   10.116.208.42    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx023.nprd.caixa   Ready     worker       3y285d    v1.25.8+27e744f   10.116.208.43    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx024.nprd.caixa   Ready     worker       3y54d     v1.25.8+27e744f   10.116.208.44    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx025.nprd.caixa   Ready     worker       2y189d    v1.25.8+27e744f   10.116.208.45    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx026.nprd.caixa   Ready     worker       3y172d    v1.25.8+27e744f   10.116.208.46    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx027.nprd.caixa   Ready     worker       3y124d    v1.25.8+27e744f   10.116.208.47    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx028.nprd.caixa   Ready     worker       3y124d    v1.25.8+27e744f   10.116.208.48    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx029.nprd.caixa   Ready     worker       3y77d     v1.25.8+27e744f   10.116.208.49    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx030.nprd.caixa   Ready     worker       3y42d     v1.25.8+27e744f   10.116.208.50    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx031.nprd.caixa   Ready     worker       3y46d     v1.25.8+27e744f   10.116.208.51    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx032.nprd.caixa   Ready     worker       3y46d     v1.25.8+27e744f   10.116.208.52    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx033.nprd.caixa   Ready     worker       3y45d     v1.25.8+27e744f   10.116.208.53    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx034.nprd.caixa   Ready     worker       2y189d    v1.25.8+27e744f   10.116.208.54    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx035.nprd.caixa   Ready     worker       3y37d     v1.25.8+27e744f   10.116.208.55    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx036.nprd.caixa   Ready     worker       3y37d     v1.25.8+27e744f   10.116.208.56    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx037.nprd.caixa   Ready     worker       3y37d     v1.25.8+27e744f   10.116.208.57    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx038.nprd.caixa   Ready     worker       3y37d     v1.25.8+27e744f   10.116.208.58    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx039.nprd.caixa   Ready     worker       2y327d    v1.25.8+27e744f   10.116.208.59    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx040.nprd.caixa   Ready     worker       3y34d     v1.25.8+27e744f   10.116.208.60    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx041.nprd.caixa   Ready     worker       3y34d     v1.25.8+27e744f   10.116.208.61    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx042.nprd.caixa   Ready     worker       2y189d    v1.25.8+27e744f   10.116.208.62    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx043.nprd.caixa   Ready     worker       3y34d     v1.25.8+27e744f   10.116.208.63    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx044.nprd.caixa   Ready     worker       3y34d     v1.25.8+27e744f   10.116.208.64    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx045.nprd.caixa   Ready     worker       3y34d     v1.25.8+27e744f   10.116.208.65    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx046.nprd.caixa   Ready     worker       3y34d     v1.25.8+27e744f   10.116.208.66    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx047.nprd.caixa   Ready     worker       3y34d     v1.25.8+27e744f   10.116.208.67    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx048.nprd.caixa   Ready     worker       3y34d     v1.25.8+27e744f   10.116.208.68    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx049.nprd.caixa   Ready     worker       3y34d     v1.25.8+27e744f   10.116.208.69    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx050.nprd.caixa   Ready     worker       3y34d     v1.25.8+27e744f   10.116.208.70    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx051.nprd.caixa   Ready     worker       2y189d    v1.25.8+27e744f   10.116.208.71    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx052.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.72    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx053.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.73    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx054.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.74    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx055.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.75    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx056.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.76    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx057.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.77    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx058.nprd.caixa   Ready     worker       555d      v1.25.8+27e744f   10.116.208.78    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx059.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.79    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx060.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.80    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx061.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.81    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx062.nprd.caixa   Ready     worker       555d      v1.25.8+27e744f   10.116.208.82    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx063.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.83    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx064.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.84    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx065.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.85    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx066.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.86    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx067.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.87    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx068.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.88    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx069.nprd.caixa   Ready     worker       554d      v1.25.8+27e744f   10.116.208.89    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx070.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.90    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx071.nprd.caixa   Ready     worker       2y164d    v1.25.8+27e744f   10.116.208.91    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx072.nprd.caixa   Ready     worker       554d      v1.25.8+27e744f   10.116.208.92    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx073.nprd.caixa   Ready     worker       2y66d     v1.25.8+27e744f   10.116.208.93    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx074.nprd.caixa   Ready     worker       2y66d     v1.25.8+27e744f   10.116.208.94    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx075.nprd.caixa   Ready     worker       2y66d     v1.25.8+27e744f   10.116.208.95    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx076.nprd.caixa   Ready     worker       2y66d     v1.25.8+27e744f   10.116.208.96    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx077.nprd.caixa   Ready     worker       2y66d     v1.25.8+27e744f   10.116.208.97    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx078.nprd.caixa   Ready     worker       458d      v1.25.8+27e744f   10.116.208.98    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx079.nprd.caixa   Ready     worker       2y66d     v1.25.8+27e744f   10.116.208.99    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx080.nprd.caixa   Ready     worker       555d      v1.25.8+27e744f   10.116.208.100   <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx081.nprd.caixa   Ready     worker       576d      v1.25.8+27e744f   10.116.208.101   <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx082.nprd.caixa   Ready     worker       650d      v1.25.8+27e744f   10.116.208.102   <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx083.nprd.caixa   Ready     worker       650d      v1.25.8+27e744f   10.116.208.103   <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx084.nprd.caixa   Ready     worker       632d      v1.25.8+27e744f   10.116.208.104   <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx085.nprd.caixa   Ready     worker       555d      v1.25.8+27e744f   10.116.208.105   <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx086.nprd.caixa   Ready     worker       555d      v1.25.8+27e744f   10.116.208.106   <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
-sh-4.2$ ^C
-sh-4.2$
