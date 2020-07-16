feign:
  hystrix:
    enabled: true

hystrix:
  command:
#       전역설정
    default:
      execution.isolation.thread.timeoutInMilliseconds: 610