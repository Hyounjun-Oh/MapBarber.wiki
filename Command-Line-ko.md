# 명령행

`--output` 이나 `--info` 가 없으면 편집기가 열립니다. 있으면 창 없이 터미널에서 작업하고, 출력 확장자가 출력 형식을 정합니다.

```bash
./mapbarber.sh room.bt --info
./mapbarber.sh room.bt --remove-islands 20 -o room_clean.bt
./mapbarber.sh room.bt --z-band 0.1 1.8 -o floor.yaml          # 옥트리 -> ROS 맵
./mapbarber.sh floor.yaml --clear-speckles 4 -o floor_clean.yaml
./mapbarber.sh floor.yaml --wall-height 2.0 -o walls.bt        # ROS 맵 -> 옥트리
./mapbarber.sh scan.pcd --remove-outliers 16 2.0 -o scan_clean.pcd
./mapbarber.sh scan.pcd -r 0.05 -o scan.bt                     # 클라우드 -> 옥트리
./mapbarber.sh path/to/drive --info                            # 프레임 폴더: 프레임, pose, 라벨
./mapbarber.sh /data/nuscenes::v1.0-mini/scene-0061 --info     # 데이터셋의 시퀀스 하나 (폴더::시퀀스)
```

출력 형식이 담지 못하는 정보가 있으면 stderr 에 출력합니다.
