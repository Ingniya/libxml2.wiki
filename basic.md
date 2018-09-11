## Parsing
### 라이브러리
```c
#include <libxml/parser.h>	// 파싱
#include <libxml/tree.h>	// Node 쓸 때 필요
```
<br />

### 타입
```c
xmlDocPtr doc;
```
* 문서파일에 대한 포인터
<br />

```c
xmlNodePtr root;
```
* 노드를 가리키는 포인터
<br />

```c
xmlChar *name;
```
* xml파일 속 문자열을 나타내는 포인터
<br /><br />

### 함수
```c
1: xmlDoc *doc = xmlParseFile("./config.xml");
2: if(!doc){
3: 	perror("Opening Config File is FAILED..\n");
4:    	return -1;
5: }
```
* <1>
  > xml파일을 구문분석하고 그 결과 데이터를 doc가 가리키게 한다<br />

* <2 ~ 5>
  > 에러체크 <br />
<br />

```c
1: xmlNode *root = xmlDocGetRootElement(doc);
2: if(!root)
3: {
4: 	perror("Getting root of DOC is FAILED..\n");
5:  	return -1;
6: }
```
* <1>
  > doc파일의 Root Element를 root가 가리키게 한다.<br />

* <2 ~ 6>
  > 에러 체크 <br />
<br />

```c
1: xmlFreeDoc(doc);
2: xmlCleanupParser();
```
* <1>
  > doc가 가리키는 힙공간 할당 해제 <br />

* <2>
  > Parsing 공간 Cleaning <br />
<br />
<br />

## Read
### 라이브러리
```c
#include <libxml/xmlreader.h>
```
<br />

### 타입
```c
xmlTextReaderPtr reader;
```
* Reader 함수들을 쓰기 위한 포인터
* xmlDocPtr처럼 문서파일을 가리키나 특정 부분만 추려서 가리키고 싶을 때 사용할 수 있다.
<br />

### 함수
```c
1: xmlTextReaderPtr reader;
2: 
3: reader = xmlReaderForFile(filename, NULL, 0);
4: if(reader == NULL){
5: 	perror("reader points NULL\n");
6:     return -1;
7: }
8: 
9: xmlFreeTextReader(reader);
```
**<3>**
```c
xmlTextReaderPtr xmlReaderForFile(const char *filename,
				const char *encoding,
                                    int options);
```
* 해당 xml파일 파싱
* filename : a file or URL
* encoding : the document encoding or NULL
* options : a combination of xmlParserOption
* 리턴값 : the new reader or NULL in case of error
<br />

**<4 ~ 7>**
* 에러체크
<br />

**<9>**
```c
void xmlFreeTextReader (xmlTextReaderPtr reader);
```
* reader가 할당받은 공간 해제
<br />
<br />

```c
1: int result;
2:
3: result = xmlTextReaderPreservePattern(reader, pattern, NULL);
4: if(result < 0){
5: 	fprintf(stderr, "%s : FAILED to add preserve pattern %s\n", filename, (const char *)pattern);
6: }
7: 
8: do {
9: 	result = xmlTextReaderRead(reader);
10: }while(result == 1);
11: if(result != 0){
12: 	fprintf(stderr, "%s : FAILED to parse\n", filename);
13:     xmlFreeTextReader(reader);
14:     return -1;
15: }
16: 
17: xmlDocPtr doc;
18: doc = xmlTextReaderCurrentDoc(reader);
19:
20: xmlFreeTextReader(reader);
21: 
22: return 0;
23: }
```
**<3>**
```c
int xmlTextReaderPreservePattern(xmlTextReaderPtr reader,
				const xmlChar *pattern,
                                    const xmlChar **namespace)
```
* pattern과 일치하는 노드와 그 노드의 조상노드들과 후손노드들만들 모아서 트리를 재정렬
* pattern : an XPath subset pattern (Element명)
* 리턴값 : a non-negative number in case of success and -1 in case of error
<br />

**<4 ~ 6>**
* 에러 체크
<br />

**<8 ~ 10>**
```c
int xmlTextReaderRead(xmlTextReaderPtr reader);
```
* 노드의 속성들을 파악하기 위한 함수
* 한 번에 한 노드씩
* 리턴값
  > 1 if the node was read successfully<br />
  > 0 if there is no more nodes to read<br />
  > -1 in case of error<br />
 
**<11 ~ 15>**
* 에러체크
* Reading을 다 못하고 루트를 빠져나온 경우를 거르는 것
<br />

**<18>**
```c
xmlDocPtr xmlTestReaderCurrentDoc(xmlTextReaderPtr reader);
```
* Reader type으로 재정렬해서 파싱한 내용을 Doc Type으로 파싱 변환
* 리턴값
  > the xmlDocPtr<br />
  > NULL in case of err<br />
<br />
<br />
