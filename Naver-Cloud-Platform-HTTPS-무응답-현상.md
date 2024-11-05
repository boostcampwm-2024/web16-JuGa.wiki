## 💣 문제 상황

ssh로 접근 가능한 public server에서 git clone 요청을 완료하지 못하는 것을 발견하였습니다. 

이에 원격 ping, curl을 이용해 [[github.com](http://github.com/)](http://github.com)에 접속을 시도해 본 결과 ssh 접속 및 ping은 정상적으로 연결이 되는 것을 보아 ssh와 ICMP 프로토콜은 허용되나 HTTPS는 허용되지 않는 것을 확인하였습니다. 

- `netstat -tna` 명령어 수행 결과

```jsx
tcp        0      0 127.0.0.1:39263         0.0.0.0:*               LISTEN     
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN     
tcp        0      0 0.0.0.0:111             0.0.0.0:*               LISTEN     
tcp        0      0 127.0.0.53:53           0.0.0.0:*               LISTEN     
tcp        0      0 127.0.0.1:39263         127.0.0.1:43504         ESTABLISHED
tcp        0    100 192.168.1.6:22          182.219.66.189:14762    ESTABLISHED
tcp        0      0 127.0.0.1:43504         127.0.0.1:39263         ESTABLISHED
tcp        0      1 192.168.1.6:43588       192.168.11.6:3306       SYN_SENT   
tcp        0      0 192.168.1.6:22          182.219.66.189:14675    ESTABLISHED
tcp        0      1 192.168.1.6:38020       20.42.65.89:443         SYN_SENT   
tcp        0      0 192.168.1.6:22          220.122.191.155:56467   ESTABLISHED
tcp        0      0 192.168.1.6:22          203.128.183.123:5153    ESTABLISHED
```

## ✨ 해결 과정

- ACG Inbound, Outbound 규칙 설정
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/0d0e4cb2-2d84-45b6-8021-3839a7af7bc7/88cfb997-e19b-453f-8d66-0095118f2c9f/image.png)
    
- ACL Inbound, Outbound 규칙 설정
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/0d0e4cb2-2d84-45b6-8021-3839a7af7bc7/535f3af0-3e50-4f62-823c-e9f977ac7abf/image.png)
    
- 이외 ACG, ACL  inbound 규칙에 모든 포트를 수정해보아도 같은 현상이 발견되는 것을 발견
- 지속적으로 HTTPS 연결이 안되는 것을 확인하고 서버 재구축을 시도했고 해결할 수 있었다.

## 👓 참고 자료