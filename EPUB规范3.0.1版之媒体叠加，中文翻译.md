[原文](http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html)、[旧版本](http://idpf.org/epub/30/spec/epub30-publications.html#refOverlays3)  

##Overview，概述  
###Purpose and Scope，目的与范围  
本节是说明。  

本规范，即EPUB媒体覆盖3.0.1，为了同步音频和EPUB内容文件的表达，对[SMIL](http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refSMIL)（Synchronized Multimedia Integration Language，多媒体同步集成语言）、包文件（[Package Document]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#gloss-package-document)）、EPUB®样式表（[EPUB®Style Sheet]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#gloss-stylesheet)）和EPUB内容文件（[EPUB Content Document]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#gloss-content-document-epub)）加以规范。  

本规范是构成EPUB3的一组相关规范中的一个，是用于以XML和Web标准为基础的数字出版物进行交换和传递格式的第三次重大修订。对本规范的阅读、理解不能离开构成EPUB3的其它规格：   
*   EPUB3 Overview，EPUB3概述（[EPUB3Overview](http://www.idpf.org/epub/301/spec/epub-contentdocs.html#refEPUB3Overview)），提供关于EPUB的信息概述和到其它三个EPUB文件的路线图。应首先阅读EPUB3概述。  
*   EPUB Publications3.0.1，出版物301（[Publications301](http://www.idpf.org/epub/301/spec/epub-contentdocs.html#refPublications3)），为EPUB出版物的每个[rendition](http://www.idpf.org/epub/301/spec/epub-contentdocs.html#gloss-rendition)定义出版物级别的语义和总体合规要求。   
*     EPUB内容文档3.0.1（[ContentDocs301](http://idpf.org/epub/30/spec/epub30-publications.html#refContentDocs3)，为用于EPUB出版物内容的XHTML，SVG和CSS加以定义。   
*     EPUB Open Container Format(OCF)3.0.1，开放容器格式（OCF）3.0.1（[OCF301](http://www.idpf.org/epub/301/spec/epub-contentdocs.html#refOCF3)），为封装一组相关的资源到一个单一文件（ZIP）的EPUB容器（[EPUB Container](http://www.idpf.org/epub/301/spec/epub-contentdocs.html#gloss-container)）对格式和处理模型进行定义。  

###Relationship to Other Specifications，与其它规范的关系  

本节是说明。 

本规范依赖于[SMIL](http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refSMIL)的一个子集，自其派生出EPUB媒体叠加的元素和属性，定义见[Media Overlay Document Definition](http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#sec-overlays-def)。  
 
###Terminology，术语  
#### EPUB Publication，EPUB出版物  
打包在[EPUB Container(EPUB容器)]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-container)里的含有一个或者多个[Rendition(渲染)](http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-rendition)的集合，符合本规范及其[配套规范]( http://www.idpf.org/epub/301/spec/epub-publications.html#sibling-specs)。  

#### Rendition，渲染  
逻辑文件的一个实体，由一组相互关联的资源组成，表达对某个EPUB出版物的特定处理。  
 
#### Default Rendition，默认渲染   
[Container – META-INF/container.xml]( Container – META-INF/container.xml)  [OCF301]( http://www.idpf.org/epub/301/spec/epub-publications.html#refOCF3)文件里第一个rootfile元素里所列的Rendition。  .

#### Publication Resource，出版物资源  
包含内容或指令的资源，它对EPUB出版物的至少一个Rendition贡献逻辑和渲染方式。缺了这些资源，出版物的处理有可能不是[Author(作者)]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-author)所打算的。出版物资源的例子有包文件（[Package Document]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#gloss-package-document)、EPUB内容文件（[EPUB Content Documents]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub)）、EPUB 样式表（[Style Sheets]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-stylesheet)）、音频、视频、图像、嵌入字体和脚本。  
除了包文件本身，用作处理某个Rendition所需的出版物资源列在该Rendition的[manifest]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-manifest-elem)，并且打包在[EPUB Container]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-container)文件里（除非在[Publication Resource Locations]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-resource-locations)（[Publications301]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refPublications3)）另有规定）。   
不是出版物资源的资源例子包括：Package Document [link](http://www.idpf.org/epub/301/spec/epub-publications.html#sec-link-elem) （[Publications301]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refPublications3)）元素所指定的，以及在向外打开的超链接里指定、在EPUB容器外面落实的资源
（例如，由[HTML5]( http://www.idpf.org/epub/301/spec/epub-publications.html#refHTML5)的[a](http://www.w3.org/TR/html5/Overview.html#the-a-element)元素的href属性引用的）。  

#### EPUB Content Document，EPUB内容文件   
符合EPUB内容文件定义之一（[XHTML]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-xhtml) 或 [SVG]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-svg)）的出版物资源。  
EPUB内容文件是核心媒体类型（[Core Media Type]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-core-media-type)）类型资源，因此可以不加[fallbacks]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-fallback-processing-flow) （[Publications301]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refPublications3)）就放入EPUB出版物。  

#### XHTML Content Document，XHTML内容文件   
符合[HTML5]( http://www.idpf.org/epub/301/spec/epub-publications.html#refHTML5)描述，定义在[XHTML Content Documents]( http://www.idpf.org/epub/301/spec/epub-contentdocs.html#sec-xhtml)（[ContentDocs301]( http://www.idpf.org/epub/301/spec/epub-publications.html#refContentDocs3)）的EPUB内容文件。  
XHTML内容文件使用HTML5的[XHTML syntax]( http://www.w3.org/TR/html5/Overview.html#the-xhtml-syntax)语法。  

#### SVG Content Document，SVG内容文件   
符合[SVGContent Document]( http://www.idpf.org/epub/301/spec/epub-contentdocs.html#sec-svg) （[ContentDocs301]( http://www.idpf.org/epub/301/spec/epub-publications.html#refContentDocs3)）里所列明之限制的EPUB内容文件。   

#### EPUB Navigation Document，EPUB导航文件   
专门的XHTML内容文件，内含人、机可读的全球导航信息，符合[EPUB Navigation Documents] (http://www.idpf.org/epub/301/spec/epub-contentdocs.html#sec-xhtml-nav)（[ContentDocs301]( http://www.idpf.org/epub/301/spec/epub-publications.html#refContentDocs3)）里面所写的限制。  
  
#### Core Media Type，核心媒体类型  
一组不需要fallback的出版物资源类型。更多信息请参[Publication Resources]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-publication-resources) （[Publications301]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refPublications3)）。   

#### Package Document，包文件  
如[Package Documents]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-package-documents) （[Publications301]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refPublications3)）所定义的出版物资源，带有关于EPUB出版物的某个rendition的书目和结构的元数据。  
 
 
#### Manifest，仓单  
所有出版物资源的列表，它们构成某个EPUB出版物的规定rendition。 
更多信息请参[Manifest]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-manifest-elem) （[Publications301]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refPublications3)）。  

#### Spine，书脊  
出版物资源--EPUB内容文件（[Content Documents]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub)）就是典型例子--的有序列表，代表出版物的给定rendition的默认阅读顺序。  
更多信息请参[spine](http://www.idpf.org/epub/301/spec/epub-publications.html#sec-spine-elem)（[Publications301]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refPublications3)）。  

#### Media Overlay Document，媒体叠加文件  
属于XML文件，它把XHTML内容文件（[XHTML Content Document]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-xhtml)）与事先录制的旁白声频相关联，以便同步播放，如本节所定义。  

#### Text-to-Speech (TTS)，文本到语音   
使用合成声音对EPUB出版物的文本内容进行处理。  

#### EPUB Style Sheet (or Style Sheet)，EPUB样式表   
是符合[EPUB Style Sheets]( http://www.idpf.org/epub/301/spec/epub-contentdocs.html#sec-css)所定义的CSS样式表。  

#### Viewport，视口  
EPUB阅读系统的一个区域，通过它EPUB出版物可视化地呈现给用户[User]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-user)。  

#### CSSViewport，CSS视口 
能够显示CSS样式化内容的视口。  

#### EPUB Container (or Container)，EPUB容器   
用于EPUB出版（[Publication]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#gloss-epub-publication)）、基于ZIP的打包与发行格式，定义在[OCF3]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refOCF3)。  

#### Author，作者   
负责生成EPUB出版物的人或组织，不一定是所含内容或资源的创作者。  

#### User，用户  
使用EPUB阅读系统消费EPUB出版物的个体。   

#### EPUB Reading System (or Reading System)，EPUB阅读系统   
按照与EPUB3本规范及其[配套规范]( http://www.idpf.org/epub/301/spec/epub-publications.html#sibling-specs)相符的方式将EPUB出版物（[Publication]( http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#gloss-epub-publication)）呈现给用户的系统。  
 


'''EPUB Publication， EPUB出版物'''  

含有一组相关[http://idpf.org/epub/30/spec/epub30-overview.html#gloss-publication-resource-cmt-or-foreign 资源]且打包在[http://idpf.org/epub/30/spec/epub30-overview.html#gloss-container EPUB容器]的逻辑文件实体，由本规范及其[http://idpf.org/epub/30/spec/epub30-overview.html#sibling-specs EPUB3 成套规范sibling specifications]定义 。

'''Publication Resource，出版物资源'''

包含内容或指导的资源，用于EPUB出版物的逻辑和渲染。缺了这些资源，出版物有可能不按照作者所打算的渲染。出版物资源的例子有包文件（Package Document）、EPUB内容文件（Content Documents）、 EPUB 样式表（Style Sheets）、声频视频、图像、嵌入字体和脚本 。

除了包文件本身，出版物资源都应该列在manifest，且必须——除非在[http://idpf.org/epub/30/spec/epub30-publications.html#sec-resource-locations Publication Resource Locations]另有规定——捆绑在EPUB容器文件。 

不是出版物资源的资源例子包括：[http://idpf.org/epub/30/spec/epub30-publications.html#sec-link-elem Package Document link]元素所指定的，以及在向外打开的超链接里指定、在EPUB容器外面落实的资源
(例如，由[HTML5](http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refHTML5)的[http://www.w3.org/TR/html5/Overview.html#the-a-element a]元素的href属性引用的)。

'''EPUB Content Document，EPUB内容文件'''

符合EPUB内容文件定义之一([http://idpf.org/epub/30/spec/epub30-overview.html#gloss-content-document-epub-xhtml XHTML] 或 [http://idpf.org/epub/30/spec/epub30-overview.html#gloss-content-document-epub-svg SVG])的出版物资源。
EPUB内容文件是核心媒体类型资源，因此可以不加[http://idpf.org/epub/30/spec/epub30-publications.html#sec-fallback-processing-flow fallbacks]就放入EPUB出版(Publication)。

'''XHTML Content Document，XHTML内容文件'''

符合[HTML5](http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refHTML5)描述，定义在[http://idpf.org/epub/30/spec/epub30-contentdocs.html#sec-xhtml XHTML Content Documents]的EPUB内容文件。

XHTML内容文件使用[HTML5](http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refHTML5)的[http://www.w3.org/TR/html5/Overview.html#the-xhtml-syntax XHTML syntax]语法. 

'''SVG Content Document，SVG内容文件''' 
符合[http://idpf.org/epub/30/spec/epub30-contentdocs.html#sec-svg SVGContent Document]里所列明之限制的EPUB内容文件。

'''EPUB Navigation Document，EPUB导航文件''' 
专门的XHTML内容文件，内含人、机可读的全球导航信息，符合[http://idpf.org/epub/30/spec/epub30-contentdocs.html#sec-xhtml-nav EPUB Navigation Documents]里面所写的限制。

'''Core Media Type，核心媒体类型''' 
一组不需要fallback的[http://idpf.org/epub/30/spec/epub30-overview.html#gloss-publication-resource-cmt-or-foreign Publication Resource]类型。更多信息请参[http://idpf.org/epub/30/spec/epub30-publications.html#sec-publication-resources Publication Resources]。

'''Package Document，包文件''' 
如[http://idpf.org/epub/30/spec/epub30-publications.html#sec-package-documents Package Documents]所定义，带有关于EPUB出版物的书目、结构元数据的出版(Publication)资源。

'''Manifest，布置清单''' 
构成EPUB出版物的所有出版(Publication)资源列表。
更多信息请参[http://idpf.org/epub/30/spec/epub30-publications.html#sec-manifest-elem Manifest]

'''Spine'''
出版物资源的有序列表，代表出版物的默认阅读顺序，EPUB内容文件就是典型。

'''Media Overlay Document，媒体叠加文件  
'''
属于XML文件，它把XHTML内容文件与事先录制的旁白声频相关联，以便同步播放，定义在[http://idpf.org/epub/30/spec/epub30-overview.html#refOverlays3 MediaOverlays30]。

'''Text-to-Speech (TTS)，语音合成''' 
使用合成声音对EPUB出版物的文本内容进行处理。

'''EPUB Style Sheet (or Style Sheet)，EPUB样式表'''  

是符合[EPUB Style Sheets](http://www.idpf.org/epub/301/spec/epub-contentdocs.html#sec-css)所定义的CSS样式表。

'''Viewport，视口'''  

EPUB阅读系统的一个区域，通过它EPUB出版物可视化地呈现给用户。

'''CSSViewport，CSS视口'''   
能够显示CSS样式内容的视口。

'''EPUB Container (or Container)，EPUB容器'''

用于EPUB出版物、基于ZIP的打包与发行格式，定义在[http://idpf.org/epub/30/spec/epub30-overview.html#refOCF30 OCF3]. 

'''Author，作者'''  

负责生成EPUB出版物的人或组织，不一定是所含内容或资源的创作者。

'''User，用户'''

使用EPUB阅读系统消费EPUB出版(Publication)的个体。 
'''
EPUB Reading System (or Reading System)，EPUB阅读系统'''
 
按照与EPUB3本规范及其相关规范相符的方式将EPUB出版物呈现给用户的系统。
###Typographic Conventions，排字约定  
## 排字协议     

本规范使用下列排字协议：  
标记  
所有的标记（元素、attributes、properties）、代码（JS、伪代码）、机器可处理值（字符串、字符、媒体类型）以及文件名，都用橘红色单格字体。  
标记  
到标记的链接以及代码定义，都用橘红色单格字体，并且使用下划线标记。只链接每节的第一个实例。  
http://www.idpf.org/  
URI使用海军蓝单格字体。  
超链接  
超链接使用蓝色下划线。  
[引用]  
规范性和说明性的引用都放在方括号里。  
术语  
“术语”里定义的术语要大写。  
术语定义的链接，用蓝色下划线虚线。只链接每节的第一个实例。  
	  规范性元素、attributes和properties定义，放在蓝色文本框里。  
说明性的标记例子放在白色文本框。  
	 注  
	 说明性标注放在黄色文本框里，以“注”开头。  

	 注  
	 说明性警示放在红色文本框里，以“小心”开头。   

###Conformance Statements，合规声明  
本文件的关键字"MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL"（“必须”，“不可”，“要求”，“应该”，“不要”，“应该”，“不应该”，“推荐”，“可能”，和“可选”）应该按照[http://idpf.org/epub/30/spec/epub30-publications.html#refRFC2119 RFC2119]的描述进行解读。

本规范的所有章节，除非标有“本节为说明性内容”的，都是规范性的。加给章节的说明状态适用于所有它们包含的内容和小节。

本规范的所有例子都是说明性的。

##Namespace prefix mappings，命名空间前缀映射  

##Media Overlay Document Definition，媒体叠加文件定义=

###Introduction，简介  

本节只是说明 

带有同步声频叙述特色的书见于为阅读阻碍人士（制作）的主流电子书、教育工具和电子书格式。在EPUB3，这些类型的书使用媒体叠加文件来制作，对预录制的声频叙述描述定位、以及如何与EPUB内容文件标记相关联。媒体叠加的文件格式被定义为[SMIL](http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html#refSMIL)的子集，这是W3C推荐用于在XML里同步多媒体信息的。 

媒体叠加特性的设计，对不支持该特性的EPUB阅读系统是透明的。在EPUB出版物里添加媒体叠加，并不影响那些不识别媒体叠加的阅读系统把该出版物作为“正常的”EPUB出版物进行渲染的能力。

虽然本规范的将来版本有可能合并对视频媒体的支持（如，同步化的文本/手语书），本版本只支持EPUB内容文件和声频媒体的同步。

###Content Conformance 内容合规  

一个媒体覆盖文件[http://idpf.org/epub/30/spec/epub30-mediaoverlays.html#gloss-media-overlay-document  Media Overlays document]必须满足以下所有指标： 


文件属性（Document Properties）

    › 必须满足XML合规[http://idpf.org/epub/30/spec/epub30-publications.html#sec-xml-constraints XML Conformance]里面为XML文件定义的约束 
    › 对于附录[http://idpf.org/epub/30/spec/epub30-mediaoverlays.html#app-overlays-schema Appendix A, Media Overlays Schema]里面定义的媒体叠加schema必须是有效的，并且符合[http://idpf.org/epub/30/spec/epub30-mediaoverlays.html#sec-overlays-def 媒体叠加文件 Definition]里面的所有内容合规约束。
    › 它的成书必须体现，如[http://idpf.org/epub/30/spec/epub30-mediaoverlays.html#sec-media-overlays-structure Structure]所说的，与其关联的EPUB内容文件的结构。   
    › 作者必须避免使用脚本来控制嵌入在EPUB内容文件里面的视频、声频，见[http://idpf.org/epub/30/spec/epub30-mediaoverlays.html#sec-audio-video Embedded Audio and Video]所述的。
    › 它应该按照[http://idpf.org/epub/30/spec/epub30-mediaoverlays.html#sec-docs-semantic-inflection Semantic Inflection]所描述的在合适的地方使用语义标记。
    › 它必须按照[http://idpf.org/epub/30/spec/epub30-mediaoverlays.html#sec-docs-package Packaging]所示意的和EPUB出版物打包在一起。  

文件属性（File Properties）

    › 媒体叠加文件的文件扩展名应该使用smil。

###Reading System Conformance，阅读系统合规条件 
EPUB阅读系统对媒体叠加的支持是可选性质的。支持媒体叠加的阅读系统模型满足下面所有的条件： 

    › 它处理媒体叠加文件，必须符合Media Overlay Document Definition里面所表达的全部阅读系统合规约束。
    › 它必须支持XHTML内容文件，可以支持SVG 内容文件。
    › 必须按照Basic Playback所描述的渲染媒体叠加元素。
    › 如[http://idpf.org/epub/30/spec/epub30-mediaoverlays.html#sec-rsconf-navigation Navigation]里讨论的，它必须允许用户在媒体叠加被播放的时候可以导航。 
    › 它必须，如[http://idpf.org/epub/30/spec/epub30-mediaoverlays.html#sec-embedded-media Embedded Audio and Video]所述的，遵守嵌入在EPUB内容文件里引用的视频、声频的相关规则（It must adhere to rules
      regarding referenced audio and video embedded in the EPUB Content Document, as stated in Embedded Audio and Video）。
    › 带TTS功能的阅读系统必须符合[http://idpf.org/epub/30/spec/epub30-publications.html#confreq-rs-epub3-tts Reading System Text-to-Speech Conformance Requirements, Publications30]。
    › 它必须提供[http://idpf.org/epub/30/spec/epub30-mediaoverlays.html#sec-behaviors-skip-escape Skippability and Escapability]所描述的可跳过、退出特性。  


不支持媒体叠加的阅读系统模型满足下面所有的条件： 

    › manifest里面item元素的media-overlay属性，以及manifest里面media-type属性值等于application/smil+xml的item元素，它都必须忽略。  

###Media Overlay Document Definition，媒体叠加文件定义  
####smil，元素
####head，元素

####metadata，元素

####body，元素

####seq，元素

####par，元素

####text，元素

####audio，元素

##Creating Media Overlays，生成媒体叠加  
###Overview，概述  

###Relationship to the EPUB Content Document，和EPUB内容文件的关系  
####Structure，结构  
####Granularity，粒度  
####Embedded Audio and Video，嵌入的音频视频  
####TTS，语音合成   
###Semantic Inflection，语义变化  
### Associating Style Information，附样式信息  
###Packaging，打包  
####Including Media Overlays，加媒体叠加  
####Media Overlays Metadata Vocabulary，媒体叠加元数据词汇  

##PlaybackBehaviors，播放行为  
###Loading the Media Overlays，加载媒体叠加  
###Basic Playback，基本播放（功能）  
####Timing and Synchronization，定时与同步  
####Rendering Audio，音频处理  
####Rendering EPUB Content，处理处理EPUB内容文件元素  
###Interacting with the EPUB Content Documents，与EPUB内容文件交互  
####Navigation，导航  
####Embedded Audio and Video，嵌入的音频与视频  
####TTS，语音识别   

###Skippability and Escapability，快进与退出  
####Skippability，快进快退  
####Escapability，逸出  
##附录A Media Overlays Schema，媒体叠加架构  
##附录B Examples of Clock Values，时钟值实例  
##附录C 致谢与贡献人名录  
