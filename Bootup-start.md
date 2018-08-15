참고자료1.(스크립트생성) http://www.rasplay.org/?p=4854

참고자료2.(디버깅) https://confluence.atlassian.com/kb/starting-service-on-linux-throws-a-no-such-file-or-directory-error-794203722.html

스크립트 init.d로 복사

    cp /home/pi/PuttingWebController/RPi_FieldController/initdscript/puttingclient /etc/init.d/


스크립트 등록

    sudo chown pi:pi /etc/init.d/puttingclient
    sudo chmod 755 /etc/init.d/puttingclient
    sudo update-rc.d puttingclient defaults
    sudo reboot

수동시작/정지

    sudo /etc/init.d/puttingclient start
    sudo /etc/init.d/puttingclient stop
