## Admin
* [django-ajax-selects](https://github.com/crucialfelix/django-ajax-selects): FK 자동완성
    * [django-autocomplete-light](https://github.com/yourlabs/django-autocomplete-light)(이하 DAL)에 비해 인기도는 낮지만 장점 존재
        * 필수로 추가하는 URL에 기본 staff 권한 부여, DAL은 기본 보안 없음
        * Admin에서만 사용시 Form 만들 필요 없음, DAL은 Form 생성 필수
    * [ModelAdmin.raw_id_fields](https://docs.djangoproject.com/en/2.0/ref/contrib/admin/#django.contrib.admin.ModelAdmin.raw_id_fields)로 대체 가능
* [django-adminactions](https://github.com/saxix/django-adminactions/): 다양한 Admin 추가 action, 예) Excel Export
* [django-admin-view-permission](https://github.com/ctxis/django-admin-view-permission): view 권한 추가
* [django-admin-easy](https://github.com/ebertti/django-admin-easy): Admin Util
## Audit
* [django-simple-history](https://github.com/treyhunner/django-simple-history): model 변경 히스토리
* [django-field-history](https://github.com/grantmcconnaughey/django-field-history): field 변경 히스토리
## Caching
* [django-cacheops](https://github.com/Suor/django-cacheops): Model 자동 cache, *주의: 필드 변경시 invalide 호출 필수
## Debugging
* [django-debug-toolbar](https://github.com/jazzband/django-debug-toolbar/): Profile Request/Response
* [django-querycount](https://github.com/bradmontgomery/django-querycount/)
## Field
* [django-countries](https://github.com/SmileyChris/django-countries/)
* [django-location-field](https://github.com/caioariede/django-location-field/)
* [django-storages](https://bitbucket.org/david/django-storages/src/): S3 기반 FileField
## Flow
* [django-fsm](https://github.com/kmmbvnr/django-fsm/): FSM 지원
## Mobile
* [django-push-notifications](https://github.com/jleclanche/django-push-notifications)
## Model
* [django-model-utils](https://github.com/jazzband/django-model-utils/)
    * TimeStampedModel: created, modified 필드 지원
    * Choices
* [django-safedelete](https://github.com/makinacorpus/django-safedelete)
    * on_delete=PROTECT
## Queue
* [django-rq](https://github.com/ui/django-rq): Redis 기반 Queue, 다른 라이브러리와 달리 설정이 매우 간편
## Setting
* [django-configurations](https://github.com/jazzband/django-configurations): class 기반 환경 설정, 다중 상속을 통해 환경 구성 가능
* [django-constance](https://github.com/jazzband/django-constance): DB 기반 서비스 환경 설정(Static, Primitive Type)
* [django-dynamic-preferences](https://github.com/EliotBerriot/django-dynamic-preferences): DB 기반 서비스 환경 설정(Dynamic, Primitive + Model Type)
## Testing
* [factory_boy](https://github.com/FactoryBoy/factory_boy/): Model fixture
* [model-mommy](https://github.com/vandersonmota/model_mommy/): Auto Model fixture
* [django-test-without-migrations](https://github.com/henriquebastos/django-test-without-migrations)
* [locust](https://locust.io/): load test
* [ngrok](https://ngrok.com/): 외부에서 로컬 서버 접속
## Translation
* [django-rosetta](https://github.com/mbi/django-rosetta/): Admin에서 PO 파일 관리, mo 파일 자동 갱신
## More
* [django-extensions](https://github.com/django-extensions/django-extensions/): 추가적인 명령어 제공
* [django-cors-headers](https://github.com/ottoyiu/django-cors-headers)
* [django-ipware](https://github.com/un33k/django-ipware)
* [django-user_agents](https://github.com/selwin/django-user_agents)
* [django-braces](https://github.com/brack3t/django-braces/): 다양한 mixin 제공
## Article
* python clean code: https://medium.com/eldarion/how-we-maintain-high-levels-of-code-quality-14c8e127e549
* My essential django package list: https://spapas.github.io/2017/10/11/essential-django-packages/
* patch: http://www.alexandrejoseph.com/blog/2015-08-21-python-mock-example.html
* patch: http://fgimian.github.io/blog/2014/04/10/using-the-python-mock-library-to-fake-regular-functions-during-tests/
* mock.side_effect: https://www.programcreek.com/python/example/15532/mock.side_effect
* TDD + django + pycharm: https://anvileight.com/blog/2016/03/22/test-driven-development-with-python-using-pycharm/
* BDD + django + pycharm: https://anvileight.com/blog/2016/04/12/behavior-driven-development-pycharm-python-django/
* Django Log: https://medium.com/@lincolnloop/django-logging-the-right-way-343e03fc7c5a
* DRF + React: https://www.valentinog.com/blog/tutorial-api-django-rest-react/
## Site
* Source Desc: http://www.cdrf.co/
## Talk
* 비트패킹 파이썬 개발 후기: https://www.pycon.kr/2016apac/program/10