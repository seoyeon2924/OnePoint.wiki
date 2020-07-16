siege -c3 -t10S -v --content-type "application/json" 'http://localhost:8086/refunds POST {"memberId":"0001" ,"refundAmount":"100", "type":"refundCancel"}'
