1. bed file 을 만들어야 하는뎁

1.1 ensemble 에서 가서 trascript를 검색해

1.2 그 다음에 해당 Transcrript ID를 누르고 Exon을 클릭해
![스크린샷 2019-10-15 오후 12 35 25](https://user-images.githubusercontent.com/47770288/66798295-7a4c1100-ef48-11e9-966b-dcb4ebb94c24.png)

1-3 여기서 엑손 위치 정보를 가져와

![스크린샷 2019-10-15 오후 12 38 05](https://user-images.githubusercontent.com/47770288/66798349-b0899080-ef48-11e9-9eb4-a97a68217900.png)

1.4 UCSC로 가서 custom track 을 클릭해
![스크린샷 2019-10-15 오후 12 39 17](https://user-images.githubusercontent.com/47770288/66798400-d9118a80-ef48-11e9-9d06-3ccb234effd5.png)

1.5 여기서 add custom track 을 클릭하고
아래와 같이 bed file 정보를 넣는다. exon 정보를 클릭해서 넣음돼
![스크린샷 2019-10-15 오후 12 39 50](https://user-images.githubusercontent.com/47770288/66798440-f21a3b80-ef48-11e9-8712-078ca4b0cf1c.png)



browser position chr19: 797425-804582
track name=ENST00000590887 description="High risk" color=204,51,0,
#chrom chromStart chromEnd
chr19   797425 797505
chr19   799413 799443
chr19   803561 803636
chr19   804036 804438
chr19   804532 804582


2. ENG로 바로 만들기
https://genome.ucsc.edu/cgi-bin/hgTables
여기서 region 입력하고 identifire에다가 원하는 ENST 아이디만 넣음 바로 완성 