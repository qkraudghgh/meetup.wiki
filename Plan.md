## Features

* Web
  * 밋업 이벤트 생성
    * 좌표 검색 및 변환
  * 캘린더 형태로 밋업 리스트
    * 밋업 상세 내용 확인
      * 이벤트 상세내용
      * 참석자 명단
      * 구글맵으로 장소 표시
      * 참석 및 불참
  * 밋업 검색
    - 날짜별
    - 밋업 아이디
    - 카테고리
    - 유저
  * 밋업 댓글 
* Bot
  * 밋업 이벤트 생성
    * 좌표 검색 및 변환
  * 밋업 검색
    * 날짜별
    * 밋업 아이디
    * 카테고리
    * 유저
  * 참석 및 불참

## Architecture

![architecture](https://github.com/qkraudghgh/meetup/blob/master/images/architecture.png)

## Dependencies

### Frontend
* Angular Calendar : [https://github.com/mattlewis92/angular-calendar](https://github.com/mattlewis92/angular-calendar)
* Angular Material2 : [https://material.angular.io/](https://material.angular.io/)

### Backend API

* RESTful API : [https://github.com/emicklei/go-restful](https://github.com/emicklei/go-restful)
* OAuth2 : [https://github.com/golang/oauth2](https://github.com/golang/oauth2)
* Slack Webhooks : [https://api.slack.com/incoming-webhooks](https://api.slack.com/incoming-webhooks)

### Database

* MariaDB : [https://mariadb.com/](https://mariadb.com/)

### Bot

> Integration이 없어지고 Slack App으로 통합됐습니다.

* Slack App : [https://api.slack.com/slack-apps](https://api.slack.com/slack-apps)
* Hubot : [https://hubot.github.com/](https://hubot.github.com/)