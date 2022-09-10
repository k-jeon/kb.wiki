## Trend

* ARPANET (인터넷의 시초)이 개발된 지 50년이 지났고, World Wide Web은 30년이 되었다
* 인터넷 기술이 발전함에 따라 많은 변화가 있었고 앞으로도 있을 것이다
  - 웹 기반의 이메일, 검색, sns, 온라인 지도, 비디오 스트리밍
  - 이런 서비스들의 인기 <-> 빠른 인터넷 접속
* 이 변화들이 서버사이드 혹은 클라우드 컴퓨팅이라는 트렌드를 가속하고 있다

* 과거에는 client-side 에서 하던 일들을 server-side 에서 하게 됨
  - email, photo and video storage, office application
* 사용자와 소프트웨어 공급자 모두에게 장점이 있음
  - 사용자 편의: 여러 가지 디바이스에서 일관적인 사용
  - 공급자 편의: 
    - ease of management
    - ubiquity of access
    - faster application development: simpler to make changes and improvements
    - can restrict their hardware deployment to a few well-tested configurations
  - Server-side computing allows for faster introduction of new hardwrae innovations
  - Data center economics allow many application services to run at a low cost per user
    - Servers may be shared among thousands of active users
      - better utilization
    - computation and storage itself may become cheaper in a shared service
      - e,g., email attachment
  - Servers and storage in a data center can be easier to manage than the desktop or laptop equivalent because they are under control of a single, knowledgeable entity

* 어떤 workload 는 massive computing infrastructure 를 필요로 함
  * (웹, 이미지) 검색 서비스
  * language translation and machine learning

* Server-side 컴퓨팅과 인터넷 서비스라는 트렌드가 새로운 클래스의 컴퓨팅 시스템을 만들었다
* 우리는 이것을 *warehouse-scale computers* 라고 이름을 붙였다
  * distinguished by massive scale of their software infrastructure, data repository and hardware platform

## Warehouse-scale Computers

* Scale 만이 특징적인 것은 아니다 -- 기존 데이터센터와 다른 점은?
<!--
Data centers are buildings where multiple servers and communication gears are co-located because of their common environmental requirements and physical security needs, and for ease of maintenance. In that sense, a WSC is a type of data center. Traditional data centers, however, typically hosts a large number of relatively samll- or medium-sized applications, each running on a dedicated hardware infrastructure that is de-coupled and protected from other systems in the same facility. Those data centers host hardware and software for multiple organizational units or even different companies. Different computing systems within such a data center often have little in common in terms of hardware, software, or maintenance infrastructure, and tend not to communicate with each other at all.
-->
* 데이터센터는 여러개의 서버와 네트워크 장비들이 모여있는 시설
  * 환경적인 요구사항 (항온/항습, 내진 등)과 물리적인 보안 요구사항 및 관리 편의성
* WSC도 데이터센터의 한 종류
* 데이터센터는 중소 규모의 어플리케이션들이 각각 독립된 하드웨어에서 수행됨
* 데이터센터는 여러 조직/회사의 하드웨어와 소프트웨어를 수용
* 다양한 종류의 하드웨어, 소프트웨어가 활용되며 서로 통신하지 않음

<!--
WSCs currently power the services offered by companies such as Google, Amazon, Facebook, Microsoft, Alibaba, Tencent, Baidu, and others. They differ significantly from traditional data centers: they belong to a single organization, use a relatively homogeneous hardware and system software platform, and share a common systems management layer. Often, much of the application, middleware, and system software is built in-house compared to the predominance of third-party software running in conventional data centers. Most importantly, WSCs run a smaller number of very large applications (or internet sevices), and the common resource management infrastructure allows significant deployment flexibility. The requirements of homogeneity, single-organization control, and enhanced focus on cost efficiency motivate designers to take new approaches in constructing and operating these systems.
-->
* 하지만 WSC 는 단일 조직에 속한 것을 말한다
* 상대적으로 균일한 하드웨어와 시스템 소프트웨어 플랫폼을 사용하며, 공통의 시스템 관리 레이어를 사용
* 대부분의 어플리케이션, 미들웨어, 시스템 소프트웨어는 in-house로 개발된다
  * 전통적인 데이터센터에서는 3rd party 소프트웨어가 돌아간다
* WSC에서는 적은 수의 매우 큰 어플리케이션(또는 인터넷 서비스)이 돌아간다
* common resource management infrastructure allows significant deployment flexibility
* 균일성, 단일 조직의 관리, 비용효율성에 대한 높은 관심이 설계자들이 만들고 운영하는데에 새로운 접근법을 택하게 함

<!--
Although initially designed for online data-intensive web workloads, WSCs also now power public clouds such as those from Amazon, Google, and Microsoft. Such public clouds do run many small applications, like a regular data center. However, as seen by the provider, all of these applications are identical VMs, and they access large, common services for block and database storage, load balancing, and so on, fitting very well with the WSC model. Over the years, WSCs have also adapted to incorporate industry standards and more general purpose designs that the same infrastructure can support both large online internal services as well as large public cloud offerings, with very little deviation, and in many cases, even the same developer experience.
-->

* WSC 가 public cloud 를 운영하기도 하는데, public cloud 는 보통의 데이터센터와 같이 작은 어플리케이션들을 많이 실행하지 않나?
* 하지만 WSC의 운영자 입장에서는 Public Cloud 라는 large application 플랫폼을 운영하는 것
  * 모든 어플리케이션은 동일한 VM을 실행
  * block 이나 database storage, load balancer등 공통의 서비스를 사용
* WSC 들이 industry standard 와 general purpose design을 도입해서 large online internal service와 public cloud offering 에 대해 거의 동일한 서비스를 제공

<!--
Internet services must achieve high availability, typically aiming for at least 99.99% uptime ("four nines," or about an hour of downtime per year). Achieving fault-free operation on a large collection of hardware and system software is hard and is made more difficult by the large number of servers involved. Although it might be theoretically possible to prevent hardware failures in a collection of 10,000 servers, it would surely be very expensive. Consequently, WSC workloads must be designed to gracefully tolerate large numbers of component faults with little or no impact on service level performance and availability.
-->
* Internet service 는 높은 가용성을 가져야 함. 보통 99.99%
* 하지만 하드웨어의 오류를 1만개의 서버가 있는 상황에서 완전히 없애는 것은 매우 비쌈
* WSC workloads는 component의 오류를 우아하게 넘어갈 수 있어야 함

## Cost Efficiency at Scale
<!--
Building and operating a large computing platform is expensive, and the quality of a service it provides may depend on the aggregate processing and storage capacity available, further driving costs up and requiring a focus on cost efficiency. For example, in information retrieval systems such as web search, three main factors drive the growth of computing needs.

* Increased service popularity translates into higher request loads
* The size of the problem keeps growing--the web is growing by millions of pages per day, which increases the cost of building and serving a web index
* Even if the throughput and data repository could be held constant, the competitive nature of this market continuously drives innovations to improve the quality of results retrieved and the frequency with which the index is updated. Although some quality improvements can be achieved by smarter algorithms alone, most substantial improvements demand additional computing resources for every requests. For example, in a search system that also considers synonyms of the search terms in a query, or semantic relationships, retrieving results is substantially more expensive. Either the search needs to retrieve documents that match a more complex query that includes the synonyms, or the synonyms of a term need to be replicated in the index data structre for each term

This relentless demand for more computing capabilities makes cost efficiency a primary metric of interest in the design of WSCs. Cost efficiency must be defined broadly to account for all the significant components of cost, including hosting-facility capital and operational expenses (which include power provisioning and energy costs), hardware, software, management personnel, and repairs. Chapter 6 discusses these issues these issues in more detail.
-->
* 대형 컴퓨팅 플랫폼을 만들고 운영하는 것은 매우 돈이 많이 드는 일
* QoS 는 processing 및 storage capacity 에 달려 있음 -> 하드웨어 투자가 많이 필요
* 따라서 비용효율화에 신경을 많이 써야 함
* 예를 들어, 웹 검색 같은 시스템에서는 다음과 같은 3가지 요소가 컴퓨팅 필요의 증가를 드라이브
  * 서비스가 인기가 많아짐 -> request load 증가
  * 문제의 크기 (웹에서의 페이지 갯수 증가) -> 웹 인덱스를 만들고 서빙하는데 필요한 비용 증가
  * 시장의 경쟁 -> 추가 기능, 검색 품질 향상하는데에 추가적인 리소스 필요 (semantic search 등)
* 따라서 WSC에서는 cost efficiency가 primary metric 임
* 비용 효울성은 반드시 광범위하게 정의되어야 함. hosting facility capital, operational expenses (전력 공급 및 에너지 비용), 하드웨어, 소프트웨어, 관리인원, 수리



## Not Just a Collection of Servers

<!--
Our central point is that the data centers powering many of today's successful internet services are no longer simply a collection of miscellaneous machines co-located in a facility and wire up together. The software running on these systems, such as Gmail or web search services, executes at a scale far beyond a single machine or a single rack: it runs on no smaller a unit than clusters of hundreds to thousands of individual servers. Therefore, the machine, the computer, is itself this large cluster or aggregation of servers and needs to be considered as a single computing unit.
-->
* 단지 많은 서버/네트워크 머신이 한 군데에 모여 있는 것이 아니라는 것
* 그 시스템 위에서 실행되고 있는 소프트웨어들이 하나의 머신 또는 하나의 랙을 훨씬 뛰어넘는 규모로 실행되고 있는 것
* 따라서 단일 컴퓨터, 클러스터 (서버의 모임) 이 하나의 컴퓨팅 유닛으로 간주되어야 한다는 것

<!--
The technical challenges of designing WSCs are no less worthy of the expertise of computer systems architects than any other class of machines. First, they are a new class of large-sclae machines driven by a new and rapidly evolving set of workloads. Their size alone makes them difficult to experiment with or simulate efficiently; therefore, system designers must develop new techniques to guide design decisions. In addition, fault behavior, security, and power and energy considerations have a more significant impact in the design of WSCs, perhaps more so than in other smaller scale computing platforms. Finally, WSCs have an additional layer of complexity beyond systems consisting of individual servers or small groups of servers; WSCs introduce a significant new challenge to programmer productivity, a challenge even greater than programming the individual multicore systems that comprise the WSC. This additional complexity arises indirectly from virtualization and the large scale of the application domain and manifests itself as a deeper and less homogeneous storage hierarchy (Chapter 4), higher fault rates (Chapter 7), higher performance variability (Chapter 2), and greater emphasis on microsecond latency tolerance (Chapter 8).
-->

* 기술적인 도전은 computer system architect 가 가진 전문성이 필요하다?
* 큰 규모 때문에 실험하거나 시뮬레이션하기 어렵다
* fault behavior, security, power and energy 등이 WSC 설계에 영향을 많이 미치는데 역시 설계하기에 어려움
* programmer productivity 문제: multi core도 어려웠는데...
  * 여러개의 서버를 활용하는 프로그래밍?
  * virtualization and large scale of the application domain 
  * less homogeneous storage hierarchy
  * higher fault rates
  * higher performance variability
  * greater emphasis on microsecond latency tolerance

<!--
The objectives of this book are to introduce this new design space, describe some of the requirements and characteristics of WSCs, highlight some of the important challenges unique to this space, and share some of our experience designing, programming, and operating 
them within Google. We are fortunate to be not only designers of WSCs but also customers and programmers of the platform, which has provided us an unusual opportunity to evaluate design decisions throughout the lifetime of a product. We hope that we succeed in relaying our enthusiasm for this area as an exciting new target worthy of the attention of the general research and technical communities.
-->

## One Data Center vs. Several

* 이 책에서 고려하는 것은 하나의 데이터 센터임. 여러개는 고려하지 않음. 

## Why WSCs might matter to you

* First edition 에서는 WSC가 niche area 로 생각되겠지만, 앞으로 많은 조직들이 이런 큰 규모의 컴퓨터들을 더 낮은 가격에 구입할 수 있을거라고 주장함
* 저가 서버 수천대 규모는 많은 회사와 연구기관에서 현실이 되었음
* 그리고 심지어 싱글 랙에 있는 코어/하드웨어 스레드의 수가 10년 전 데이터센터의 코어 수에 맞먹음
  * 40 1U server, 4개의 16코어, 각 2개의 하드웨어 스레드 -> 4000개 이상의 하드웨어 스레드
<!--
However, perhaps more importantly, the explosive growth and popularity of Infrastructure-as-a-Service (IaaS) cloud computing offerings have now made WSCs available to anyone with a credit card. We believe that our experience building these systems is useful in understanding the design issues and programming challenges for the next-generation cloud computing platform.
-->
* IaaS Cloud computing 의 발전과 인기 -> 누구든 WSC 를 활용할 수 있다
  * 차세대 클라우드 컴퓨팅 플랫폼에서의 설계 이슈나 프로그래밍 챌린지를 이해하는데 도움이 될 것

## Architectural Overivew of WSCs

The hardware implementation of a WSC differs significantly from one installation to the next. Even within a single organization such as Google, systems deployed in different years use different basic elements, reflecting the hardware improvements provided by the industry. However, the architectural organization of these systems is relatively stable. Therefore, it is useful to describe this general architecture at a high level as it sets the background for subsequent discussions.

### Servers

* Low-end servers, typically in a 1U or blade 
* Mounted within a rack and interconnected using a local Ethernet switch
* Rack-level switch: 40 Gbps or 100 Gbps, uplink connections to one or more cluster level switches
* Blade 의 경우 enclosure 안에 첫번째 레벨 스위치가 있음
  * Blade 안에서는 network blade 로 PCIe 를 이용해 연결
* Google server building block
* Additional building blocks: custom accelerator (TPU)
  * TPUs are connected through custom or industry-standard interconnects at the rack (or multi-rack *pod*) level

### Storage

* Disk 와 Flash SSD는 WSC storage system의 building block
* 많은 수의 application에 durable storage를 제공하기 위해, 이 디바이스들은 data center network에 연결되어 있고, 복잡한 분산 시스템에 의해 관리됨
* DAS vs NAS
  * DAS 가 하드웨어 비용을 낮추고 네트워크 utilization 높임
  * NAS 는 deployment 를 간단하게 하고 higer QoS 제공 (컴퓨팅 잡으로부터의 interference를 피함)
* desktop class HDD 사용
* global optima 에 맞게 최적화 필요
  * key metrics: bandwidth, capacity, IOPS, tail latency, and TCP
* API
  * storage device 만 관리하는 게 아니라 unstructured/structured API 제공
  * BigTable, Dynamo, Spanner

<!--
Disks and Flash SSDs are the building blocks of today's WSC storage system. To provide durable storage to a large number of applications, these devices are connected to the data center network and managed by sophisticated distributed systems. WSC system designers need to make several tradeoffs based on their requirements. For example, should the disks and SSDs be connected directly to compute servers (Directly Attached Storage, or DAS) or disaggregated as part of Network Attached Storage (NAS)? While DAS can reduce hardware costs and improve network utilization (the network port is dynamically shared between compute and storage tasks), the NAS approach tends to simplify deployment and provide higher QoS to avoid performance interference from compute jobs. Also, WSCs, including Google's, deploy desktop-class disk drives (or their close cousins, nearline drives) instead of enterprise-grade disks to save costs. Overall, storage devices in WSCs, should aim at an aggregated view of the global optima across key metrics, including bandwidth, IOPS, capacity, tail latency, and TCO.

Distributed storage systems not only manage storage devices, but also provide unstructured and structured APIs for application developers. Google's Google File System (GFS), and later Colossus and its Cloud cousin GCS, are examples of unstructured WSC storage systems that use space-efficient Reed-Solomon codes and fast reconstruction for high availability. Google's BigTable and Amazon's Dynamo are examples of structured WSC storage that provides database-like functionality but with weaker consistency models. To simplify developers' tasks, newer generations of structured storage systems such as Spanner provide an SQL-like interface and strong consistency models.
-->

### Networking Fabrics

* Choosing a network fabric for WSCs involves a trade-off between speed, scale, and cost
* Commodity switch: 48 ports, 40-100 Gbps Ethernet -> each rack
  * 40 servers, 8 uplinks
  * 5:1 oversubscription: 8-20 Gbps per server uplink bandwidth
* cluster-level bandwidth < rack-level bandwidth
* programmers needs to exploit rack-level networking locality
* More money can remove some of the cluster-level networking bottlenecks
  * Infiniband interconnects typically scale to a few thousand ports but can cost much more than commodity Ethernet on a per port basis
* No single correct answer: spend more on networking vs. additional server and storage

### Buildings and Infrastructure

* 지금까지 이야기한 것: compute, storage, network
  * CPU, Memory, disk, and NIC in a PC 에 해댱
* PC에는 그 외에 power supply, motherboard, chassis 같은 다른 중요한 컴포넌트들이 있음
* WSC에서는 Power delivery, cooling, building infrastructure
* Building design이 WSC의 가용성과 업타임에 큰 영향을 줄 수 있음 (Chapter 4)
* 전력 공급 설계도 세밀하게 해야 함. 수천 가구에서 사용하는 전력량에 맞먹음.
* Heat
  * heat-exchange loop: 
    * circulated air cooled by fan coils on the data center floor
    * heat exchangers and chiller units
    * cooling tower that interact with the external environment
* building design, delivery of input energy, removal of waste heat -> significant fraction of data center cost

### Power Usage

* CPUs are the dominant energy consumer in WSCs
* 이 책의 첫 판에서는 메모리의 에너지 사용량이 CPU 와 비슷해진다고 했으나...
  * Thermal management 의 발전으로 CPU가 최대 성능에 가깝게 동작하게 됨
  * FBDIMM 에서 DDR3 와 DDR4 로 바뀌면서 energy management 좋아짐
  * today's systems have a higher ratio of CPU performance per gigabytes of DRAM

### Handling failures and repairs

* Scale 이 크다 보니 component faults 에 대한 대응을 software에서 해야 함
* Disk drive의 경우 연간 4%의 failure rate
* 1년에 서버 리스타트는 평균 1.2 에서 16회

