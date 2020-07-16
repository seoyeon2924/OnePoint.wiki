try {
      Thread.currentThread().sleep((long) (400 + Math.random() * 220));
    } catch (InterruptedException e) {
      e.printStackTrace();
      pointService.pointIncrease(point);
    }