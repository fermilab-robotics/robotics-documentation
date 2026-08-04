---
icon: lucide/layout-panel-left
---

# GUI issues

Not seeing your RVIZ2 or rqt_image_view visualizations? No problem! Linux requires GUI permissions before viewing them. 

Run the following commands on the development laptop or controller.

```bash
xhost +
xhost +local:docker
```

