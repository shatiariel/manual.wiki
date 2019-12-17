# CentOS_8) 사용자 지정 해상도

## 목차
- [개요](#개요)
- [설정](#설정)

## 개요
`Centos 8` 운영체제에서 `사용자 지정 해상도` 사용을 위한 가이드 문서입니다.

## 설정

맥북 가상머신에 centos 설치 후 전체화면으로 사용시 맥북 프로의 해상도(2560x1600)으로 설정할 수 없는 상태를 예로 들겠습니다.

```shell
# xrendr

Screen 0: minimum 0 x 0, current 1680 x 1050, maximum 8192 x 8192
Virtual1 connected primary 1680x1050+0+0 (normal left inverted right x axis y axis) 0mm x 0mm
   1024x768      59.95 +
   1680x1050     60.00*+
   2560x1440     59.97  
   1920x1200     59.95  
   1600x1200     59.95  
   1400x1050     60.00  
   1280x1024     59.95  
   1440x900      59.99  
   1280x960      59.99  
   1280x800      59.96  
   800x600       59.96  
   640x480       59.94  
Virtual2 disconnected (normal left inverted right x axis y axis)
Virtual3 disconnected (normal left inverted right x axis y axis)
Virtual4 disconnected (normal left inverted right x axis y axis)
...생략...
Virtual16 disconnected (normal left inverted right x axis y axis)
```

xrendr 명령어를 사용해 현재 사용중인 디스플레이와 설정할 수 있는 최대 해상도를 확인할 수 있습니다.  
최대 해상도(maximum 8192 x 8192)보다 사용하고자 하는 해상도(2560x1600)이 낮으므로 `gtf` 명령어를 사용하여 해상도 옵션을 만듭니다.

```shell
# gtf 2560 1600 60.0

  # 2560x1600 @ 60.00 Hz (GTF) hsync: 99.36 kHz; pclk: 348.16 MHz
  Modeline "2560x1600_60.00"  348.16  2560 2752 3032 3504  1600 1601 1604 1656  -HSync +Vsync


```

`Modeline` 이후 라인을 모두 복사하여 `xrendr --newmode` 명렁의 인자로 사용합니다.

```shell
# xrandr --newmode "2560x1600_60.00"  348.16  2560 2752 3032 3504  1600 1601 1604 1656  -HSync +Vsync
```

생성된 모드를 현재 사용하고 있는 모니터(본 가이드에서는 Virtual1)에 추가합니다.

```shell
# xrandr --addmode Virtual1 2560x1600_60.00
```

![Screenshot from 2019-12-17 10-22-16](https://user-images.githubusercontent.com/58589866/70987132-a465af00-2102-11ea-8de8-3a281e5b1eb4.png)

해당 해상도가 디스플레이 옵션에 생성된 것을 확인할 수 있습니다.  

화면비의 경우 `~/.config/monitors.xml` 파일의 `scale` 항목을 변경해주시면 됩니다.