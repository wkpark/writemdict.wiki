## 덤프 사용법

다음과 같은 간단한 스크립트를 만든다.

~~~python
from __future__ import unicode_literals, print_function, absolute_import, division
from writemdict import MDictWriter, encrypt_key
from ripemd128 import ripemd128
import io

# test.mdx 파일이 mdict 출력
outfile = open("test.mdx", "wb")
# temp_dir 아래에 포함시킬 파일 (예를 들어 모니위키 raw 데이터 디렉토리 data/text 혹은 html로 렌더링된 파일)
datadir = "temp_dir"
writer = MDictWriter(datadir, datadir,
                     "테스트 #1", # 타이틀
                     "오프라인 테스트용 사전 (제작자:아무개)", # 사전의 간단한 설명.
                     verbose = True,
                     encoding="utf-8")
writer.write(outfile)
outfile.close()
~~~
이것의 이름을 `dump.py` 등으로 만들어 저장후 `python dump.py` 실행
