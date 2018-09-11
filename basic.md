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


## Node
### 라이브러리
```c
#include <libxml/tree.h>
```
<br />

### 타입
```c
xmlNodePtr pNode;
```
* 노드를 가리키는 포인터
<br />

```c
Structure xmlNode
struct _xmlNode {
    void *	_private	: application data
    xmlElementType	type	: type number, must be second !	//노드의 엘레먼트타입
    const xmlChar *	name	: the name of the node, or the entity //노드의 엘레먼트명
    struct _xmlNode *	children	: parent->childs link	//자식 노드 중 첫째
    struct _xmlNode *	last	: last child link	// 자식 노드 중 막내
    struct _xmlNode *	parent	: child->parent link	// 부모 노드
    struct _xmlNode *	next	: next sibling link	// 다음 형제 노드
    struct _xmlNode *	prev	: previous sibling link	// 이전 형제 노드
    struct _xmlDoc *	doc	: the containing document End of common p	//해당 노드가 소속된 doc
    xmlNs *	ns	: pointer to the associated namespace
    xmlChar *	content	: the content
    struct _xmlAttr *	properties	: properties list	// 첫 번째 속성을 가리키는 포인터
    xmlNs *	nsDef	: namespace definitions on this node
    void *	psvi	: for type/PSVI informations
    unsigned short	line	: line number
    unsigned short	extra	: extra data for XPath/XSLT
}
```
<br />

### 함수
```c
1:  xmlChar *pName_param, *pName_prop;
2:  char *pValue_prop;
3:  pName_param = BAD_CAST ("Mode");
4:  
5:  xmlNodePtr cur_node;
6:  cur_node = nodes->nodeTab[0]->children;
7:  
8:  while(cur_node){
9:  	if(cur_node->type != XML_ELEMENT_NODE){
10:  		cur_node = cur_node->next;
11:  		continue;
12:  	}
13: 
14:  pName_prop = xmlGetProp(cur_node, BAD_CAST "name");
15:  if(pName_prop == NULL){
16:  	 perror("pName_prop points NULL");
17:      xmlXPathFreeObject(xpathObj);
18:      xmlXPathFreeContext(xpathCtx);
19:      return -1;
20:  }
21:  
22:  if(!xmlStrncmp(pName_param, pName_prop, xmlStrlen(pName_param))){
23:  	 pValue_prop = (char *)xmlGetProp(cur_node, BAD_CAST "value");
24:      if(pValue_prop == NULL){
25:          perror("pValue_prop points NULL\n");
26:          xmlXPathFreeObject(xpathobj);
27:          xmlXPathFreeContext(xpathCtx);
28:          xmlFree(pName_prop);
29:          return -1;
30:      }
31:      
32:      strlcpy(pParam->value, pValue_prop, 31);
33:      
34:      xmlFree(pName_prop);
35:      xmlFree(BAD_CAST pValue_prop);
36:      
37:      break;
38:  	}
39:      
40:      xmlFree(pName_prop);
41:      
42:      cur_node = cur_node->next;
43:  }
44:  
45:  if(cur_node == NULL){
46:  	 fprintf("There is no %s\n", (char *)pName_param);
47:      xmlXPathFreeObject(xpathObj);
48:      xmlXPathFreeContext(xpathCtx);
49:      
50:      return -1;
51:  }
52:  
53:  return 0;
```
**<3>**
```c
#include <libxml/xmlstring.h>
```
* UTF-8 인코딩 형변환 (char * -> xmlChar *)
<br />

**<6>**
* xpath로 찾은 노드에 속해있는 자식 노드들 사이에서 원하는 정보를 찾아보겠다
<br />

**<8, 42>**
* 모든 형제노드들을 뒤적이겠다
<br />

**<9 ~ 12>**
* Element인 노드만 탐색하겠다
<br />

**<14>**
* 현 노드의 속성name의 값을 읽어온다.
<br />

**<15 ~ 20>**
* 에러 처리
<br />

**<22>**<br />
구문 의미 : 찾고자하는 정보가 맞다면<br />
함수 : xmlStrncmp()
```c
#include <libxml/xmlstring.h>

int xmlStrncmp (const xmlChar *str1,
		const xmlChar *str2,
                len);
```
* 리턴값
  > <stdio.h>의 strncmp와 같다.
<br />

**<23>**
* 이 정보에 매칭되어 있는 value를 읽어온다.
<br />

**<24 ~ 30>**
* 에러 처리
<br />

**<45 ~ 50>**
* while문 밑에 도달했을 때, 원하는 정보를 찾았다면 중간에 break때문에 cur_node는 NULL이 아닐 것이지만, 못찾았다면 제일 마지막 형제노드까지 다 뒤졌을 것이기 때문에 cur_node는 NULL이다.
* 즉, cur_node == NULL이라면 원하는 정보가 없다는 것
* 그에 따른 예외 처리
<br />
<br />

# SIGNAL
## 라이브러리
```c
#include <signal.h>
```
<br />
