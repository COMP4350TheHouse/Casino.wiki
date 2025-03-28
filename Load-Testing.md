## Note
 If you are trying to run this test and it isn't working it could be because the last load test left it in a messed up state. To fix this run the following commands in `rails console`.

```
Bet.delete_all
Wager.delete_all
Session.delete_all
User.delete_all
```

## Before you run the test
make sure you have the server running and you have `jmeter` installed

## To run the Load Test
Load the file "LoadTest.jmx" into Jmeter
If you haven't run the `Create New Users` task yet press the green play button
If you have already run the `Create New Users` task select it and right click on it and disable it. The press the green play button
After this you can check the results by selecting `View Result Tree`. You should see green checkmarks on all tasks relating to `Place Bets`

## Load Test Results

1	16:11:53.282	Place Bets 1-1	Get Index	64	Success	11483	154	61	3
2	16:11:53.348	Place Bets 1-1	Login	344	Success	18159	1651	300	0
3	16:11:53.693	Place Bets 1-1	Roulette Bet	46	Success	1132	898	46	0
4	16:11:53.739	Place Bets 1-1	Roulette Bet	47	Success	1129	896	47	0
5	16:11:53.787	Place Bets 1-1	Roulette Bet	46	Success	1139	894	46	0
6	16:11:53.833	Place Bets 1-1	Roulette Bet	44	Success	1129	904	44	0
7	16:11:53.878	Place Bets 1-1	Roulette Bet	44	Success	1129	894	44	0
8	16:11:53.923	Place Bets 1-1	Horse Race	49	Success	75140	853	49	0
9	16:11:53.974	Place Bets 1-1	Horse Bet	40	Success	901	915	0	0
10	16:11:54.014	Place Bets 1-1	Horse Bet	38	Success	893	931	0	0
11	16:11:54.052	Place Bets 1-1	Horse Bet	39	Success	899	923	0	0
12	16:11:54.091	Place Bets 1-1	Horse Bet	40	Success	885	929	0	0
13	16:11:54.132	Place Bets 1-1	Horse Bet	38	Success	889	915	0	0
14	16:11:54.170	Place Bets 1-1	Send Global Chat Message	38	Success	938	907	0	0
15	16:11:54.208	Place Bets 1-1	Send Horse Race Chat Message	39	Success	926	927	0	0
16	16:11:54.248	Place Bets 1-1	Get Index	34	Success	11495	227	34	0
17	16:11:54.283	Place Bets 1-1	Login	322	Success	18125	1653	283	0
18	16:11:54.606	Place Bets 1-1	Roulette Bet	45	Success	1122	912	45	0
19	16:11:54.652	Place Bets 1-1	Roulette Bet	44	Success	1139	886	44	0
20	16:11:54.697	Place Bets 1-1	Roulette Bet	45	Success	1135	904	45	0
21	16:11:54.742	Place Bets 1-1	Roulette Bet	48	Success	1145	900	48	0
22	16:11:54.790	Place Bets 1-1	Roulette Bet	47	Success	1139	910	47	0
23	16:11:54.837	Place Bets 1-1	Horse Race	49	Success	75144	863	49	0
24	16:11:54.887	Place Bets 1-1	Horse Bet	37	Success	883	919	0	0
25	16:11:54.925	Place Bets 1-1	Horse Bet	37	Success	889	913	0	0
26	16:11:54.962	Place Bets 1-1	Horse Bet	38	Success	893	919	0	0
27	16:11:55.000	Place Bets 1-1	Horse Bet	37	Success	885	923	0	0
28	16:11:55.037	Place Bets 1-1	Horse Bet	37	Success	891	915	0	0
29	16:11:55.074	Place Bets 1-1	Send Global Chat Message	35	Success	928	909	0	0
30	16:11:55.109	Place Bets 1-1	Send Horse Race Chat Message	35	Success	922	917	0	0
31	16:11:55.144	Place Bets 1-1	Get Index	31	Success	11487	227	31	0
32	16:11:55.176	Place Bets 1-1	Login	331	Success	18107	1641	292	0
33	16:11:55.508	Place Bets 1-1	Roulette Bet	43	Success	1126	898	43	0
34	16:11:55.551	Place Bets 1-1	Roulette Bet	45	Success	1128	890	45	0
35	16:11:55.597	Place Bets 1-1	Roulette Bet	43	Success	1142	892	43	0
36	16:11:55.641	Place Bets 1-1	Roulette Bet	43	Success	1140	906	43	0
37	16:11:55.684	Place Bets 1-1	Roulette Bet	45	Success	1130	904	45	0
38	16:11:55.730	Place Bets 1-1	Horse Race	51	Success	75162	853	51	0
39	16:11:55.782	Place Bets 1-1	Horse Bet	39	Success	889	915	0	0
40	16:11:55.821	Place Bets 1-1	Horse Bet	39	Success	895	919	0	0
41	16:11:55.860	Place Bets 1-1	Horse Bet	37	Success	893	925	0	0
42	16:11:55.898	Place Bets 1-1	Horse Bet	37	Success	887	923	0	0
43	16:11:55.935	Place Bets 1-1	Horse Bet	36	Success	883	917	0	0
44	16:11:55.972	Place Bets 1-1	Send Global Chat Message	35	Success	924	901	0	0
45	16:11:56.007	Place Bets 1-1	Send Horse Race Chat Message	36	Success	918	913	0	0
46	16:11:56.043	Place Bets 1-1	Get Index	33	Success	11491	227	33	0
47	16:11:56.077	Place Bets 1-1	Login	327	Success	18117	1655	290	0
48	16:11:56.405	Place Bets 1-1	Roulette Bet	43	Success	1124	898	43	0
49	16:11:56.448	Place Bets 1-1	Roulette Bet	45	Success	1143	888	45	0
50	16:11:56.493	Place Bets 1-1	Roulette Bet	46	Success	1137	906	46	0
51	16:11:56.540	Place Bets 1-1	Roulette Bet	44	Success	1128	900	44	0
52	16:11:56.584	Place Bets 1-1	Roulette Bet	42	Success	1138	892	42	0
53	16:11:56.626	Place Bets 1-1	Horse Race	48	Success	75170	861	48	0
54	16:11:56.675	Place Bets 1-1	Horse Bet	42	Success	885	923	0	0
55	16:11:56.717	Place Bets 1-1	Horse Bet	39	Success	889	915	0	0
56	16:11:56.757	Place Bets 1-1	Horse Bet	40	Success	885	919	0	0
57	16:11:56.797	Place Bets 1-1	Horse Bet	36	Success	889	915	0	0
58	16:11:56.834	Place Bets 1-1	Horse Bet	37	Success	891	919	0	0
59	16:11:56.871	Place Bets 1-1	Send Global Chat Message	38	Success	924	909	0	0
60	16:11:56.909	Place Bets 1-1	Send Horse Race Chat Message	36	Success	918	913	0	0
61	16:11:56.945	Place Bets 1-1	Get Index	34	Success	11489	227	34	0
62	16:11:56.980	Place Bets 1-1	Login	321	Success	18111	1649	278	0
63	16:11:57.301	Place Bets 1-1	Roulette Bet	46	Success	1133	896	46	0
64	16:11:57.348	Place Bets 1-1	Roulette Bet	45	Success	1136	896	45	0
65	16:11:57.393	Place Bets 1-1	Roulette Bet	44	Success	1134	900	44	0
66	16:11:57.438	Place Bets 1-1	Roulette Bet	44	Success	1146	898	44	0
67	16:11:57.483	Place Bets 1-1	Roulette Bet	44	Success	1136	910	44	0
68	16:11:57.527	Place Bets 1-1	Horse Race	49	Success	75166	859	49	0
69	16:11:57.577	Place Bets 1-1	Horse Bet	38	Success	885	919	0	0
70	16:11:57.615	Place Bets 1-1	Horse Bet	38	Success	879	915	0	0
71	16:11:57.653	Place Bets 1-1	Horse Bet	37	Success	879	909	0	0
72	16:11:57.691	Place Bets 1-1	Horse Bet	37	Success	887	909	0	0
73	16:11:57.728	Place Bets 1-1	Horse Bet	39	Success	891	917	0	0
74	16:11:57.767	Place Bets 1-1	Send Global Chat Message	35	Success	920	909	0	0
75	16:11:57.803	Place Bets 1-1	Send Horse Race Chat Message	35	Success	928	909	0	0
76	16:11:57.838	Place Bets 1-1	Get Index	32	Success	11483	227	32	0
77	16:11:57.871	Place Bets 1-1	Login	314	Success	18121	1655	278	0
78	16:11:58.185	Place Bets 1-1	Roulette Bet	43	Success	1130	894	43	0
79	16:11:58.228	Place Bets 1-1	Roulette Bet	45	Success	1130	894	45	0
80	16:11:58.274	Place Bets 1-1	Roulette Bet	45	Success	1131	894	45	0
81	16:11:58.320	Place Bets 1-1	Roulette Bet	46	Success	1133	894	46	0
82	16:11:58.366	Place Bets 1-1	Roulette Bet	45	Success	1137	896	45	0
83	16:11:58.412	Place Bets 1-1	Horse Race	50	Success	75180	859	49	0
84	16:11:58.462	Place Bets 1-1	Horse Bet	38	Success	883	933	0	0
85	16:11:58.501	Place Bets 1-1	Horse Bet	38	Success	885	913	0	0
86	16:11:58.539	Place Bets 1-1	Horse Bet	39	Success	883	915	0	0
87	16:11:58.579	Place Bets 1-1	Horse Bet	39	Success	887	913	0	0
88	16:11:58.618	Place Bets 1-1	Horse Bet	40	Success	891	917	0	0
89	16:11:58.658	Place Bets 1-1	Send Global Chat Message	37	Success	926	909	0	0
90	16:11:58.696	Place Bets 1-1	Send Horse Race Chat Message	35	Success	920	915	0	0
91	16:11:58.732	Place Bets 1-1	Get Index	33	Success	11485	227	33	0
92	16:11:58.766	Place Bets 1-1	Login	314	Success	18117	1647	277	0
93	16:11:59.080	Place Bets 1-1	Roulette Bet	45	Success	1133	900	45	0
94	16:11:59.125	Place Bets 1-1	Roulette Bet	44	Success	1131	896	44	0
95	16:11:59.170	Place Bets 1-1	Roulette Bet	47	Success	1135	894	47	0
96	16:11:59.217	Place Bets 1-1	Roulette Bet	47	Success	1127	898	47	0
97	16:11:59.265	Place Bets 1-1	Roulette Bet	46	Success	1139	890	46	0
98	16:11:59.312	Place Bets 1-1	Horse Race	59	Success	75172	861	59	0
99	16:11:59.372	Place Bets 1-1	Horse Bet	40	Success	893	925	0	0
100	16:11:59.413	Place Bets 1-1	Horse Bet	39	Success	891	923	0	0
101	16:11:59.453	Place Bets 1-1	Horse Bet	39	Success	893	921	0	0
102	16:11:59.493	Place Bets 1-1	Horse Bet	38	Success	887	923	0	0
103	16:11:59.532	Place Bets 1-1	Horse Bet	37	Success	879	917	0	0
104	16:11:59.569	Place Bets 1-1	Send Global Chat Message	35	Success	910	897	0	0
105	16:11:59.604	Place Bets 1-1	Send Horse Race Chat Message	37	Success	924	899	0	0
106	16:11:59.641	Place Bets 1-1	Get Index	32	Success	11499	227	32	0
107	16:11:59.673	Place Bets 1-1	Login	548	Success	12242	1671	516	0
108	16:12:00.222	Place Bets 1-1	Roulette Bet	66	Success	12280	1472	31	0
109	16:12:00.288	Place Bets 1-1	Roulette Bet	64	Success	12276	1648	31	0
110	16:12:00.352	Place Bets 1-1	Roulette Bet	65	Success	12304	1670	32	0
111	16:12:00.417	Place Bets 1-1	Roulette Bet	65	Success	12270	1654	31	0
112	16:12:00.482	Place Bets 1-1	Roulette Bet	67	Success	12282	1640	32	0
113	16:12:00.550	Place Bets 1-1	Horse Race	64	Success	12216	1573	32	0
114	16:12:00.614	Place Bets 1-1	Horse Bet	64	Success	12280	1645	31	0
115	16:12:00.678	Place Bets 1-1	Horse Bet	63	Success	12276	1659	31	0
116	16:12:00.744	Place Bets 1-1	Horse Bet	68	Success	12272	1677	33	0
117	16:12:00.812	Place Bets 1-1	Horse Bet	68	Success	12260	1653	33	0
118	16:12:00.880	Place Bets 1-1	Horse Bet	64	Success	12266	1665	32	0
119	16:12:00.944	Place Bets 1-1	Send Global Chat Message	63	Success	12200	1601	31	0
120	16:12:01.008	Place Bets 1-1	Send Horse Race Chat Message	63	Success	12222	1587	31	0
121	16:12:01.072	Place Bets 1-1	Get Index	33	Success	11493	227	33	0
122	16:12:01.105	Place Bets 1-1	Login	547	Success	12234	1657	513	0
123	16:12:01.652	Place Bets 1-1	Roulette Bet	66	Success	12284	1500	33	0
124	16:12:01.718	Place Bets 1-1	Roulette Bet	67	Success	12272	1634	31	0
125	16:12:01.785	Place Bets 1-1	Roulette Bet	67	Success	12278	1638	34	0
126	16:12:01.852	Place Bets 1-1	Roulette Bet	64	Success	12288	1654	32	0
127	16:12:01.916	Place Bets 1-1	Roulette Bet	64	Success	12274	1646	32	0
128	16:12:01.980	Place Bets 1-1	Horse Race	64	Success	12248	1581	32	0
129	16:12:02.044	Place Bets 1-1	Horse Bet	63	Success	12266	1653	31	0
130	16:12:02.108	Place Bets 1-1	Horse Bet	64	Success	12272	1663	31	0
131	16:12:02.173	Place Bets 1-1	Horse Bet	63	Success	12262	1659	30	0
132	16:12:02.236	Place Bets 1-1	Horse Bet	69	Success	12274	1663	33	0
133	16:12:02.305	Place Bets 1-1	Horse Bet	64	Success	12272	1663	32	0
134	16:12:02.370	Place Bets 1-1	Send Global Chat Message	64	Success	12214	1619	32	0
135	16:12:02.434	Place Bets 1-1	Send Horse Race Chat Message	63	Success	12208	1593	31	0
136	16:12:02.497	Place Bets 1-1	Get Index	32	Success	11489	227	32	0
137	16:12:02.530	Place Bets 1-1	Login	544	Success	12238	1658	512	0
138	16:12:03.075	Place Bets 1-1	Roulette Bet	62	Success	12278	1490	30	0
139	16:12:03.138	Place Bets 1-1	Roulette Bet	63	Success	12294	1652	31	0
140	16:12:03.201	Place Bets 1-1	Roulette Bet	64	Success	12280	1648	31	0
141	16:12:03.269	Place Bets 1-1	Roulette Bet	67	Success	12282	1650	34	0
142	16:12:03.337	Place Bets 1-1	Roulette Bet	65	Success	12264	1638	32	0
143	16:12:03.402	Place Bets 1-1	Horse Race	64	Success	12230	1573	31	0
144	16:12:03.466	Place Bets 1-1	Horse Bet	63	Success	12272	1637	32	0
145	16:12:03.530	Place Bets 1-1	Horse Bet	63	Success	12248	1663	31	0
146	16:12:03.593	Place Bets 1-1	Horse Bet	64	Success	12270	1647	31	0
147	16:12:03.658	Place Bets 1-1	Horse Bet	63	Success	12258	1659	31	0
148	16:12:03.722	Place Bets 1-1	Horse Bet	65	Success	12264	1655	31	0
149	16:12:03.787	Place Bets 1-1	Send Global Chat Message	65	Success	12210	1611	33	0
150	16:12:03.853	Place Bets 1-1	Send Horse Race Chat Message	63	Success	12208	1575	31	0
151	16:12:03.916	Place Bets 1-1	Get Index	32	Success	11501	227	32	0
152	16:12:03.948	Place Bets 1-1	Login	64	Success	12203	1608	32	0
153	16:12:04.012	Place Bets 1-1	Roulette Bet	64	Success	12276	1494	31	0
154	16:12:04.076	Place Bets 1-1	Roulette Bet	63	Success	12270	1636	31	0
155	16:12:04.140	Place Bets 1-1	Roulette Bet	62	Success	12286	1642	30	0
156	16:12:04.203	Place Bets 1-1	Roulette Bet	62	Success	12284	1656	30	0
157	16:12:04.265	Place Bets 1-1	Roulette Bet	68	Success	12264	1634	35	0
158	16:12:04.333	Place Bets 1-1	Horse Race	63	Success	12230	1573	31	0
159	16:12:04.396	Place Bets 1-1	Horse Bet	65	Success	12252	1637	33	0
160	16:12:04.461	Place Bets 1-1	Horse Bet	63	Success	12298	1681	31	0
161	16:12:04.525	Place Bets 1-1	Horse Bet	63	Success	12266	1653	30	0
162	16:12:04.589	Place Bets 1-1	Horse Bet	62	Success	12262	1675	30	0
163	16:12:04.652	Place Bets 1-1	Horse Bet	62	Success	12270	1661	30	0
164	16:12:04.715	Place Bets 1-1	Send Global Chat Message	63	Success	12222	1611	31	0
165	16:12:04.781	Place Bets 1-1	Send Horse Race Chat Message	67	Success	12216	1597	34	0
166	16:12:04.849	Place Bets 1-1	Get Index	33	Success	11493	227	33	0
167	16:12:04.882	Place Bets 1-1	Login	64	Success	12205	1600	32	0
168	16:12:04.946	Place Bets 1-1	Roulette Bet	65	Success	12282	1496	32	0
169	16:12:05.012	Place Bets 1-1	Roulette Bet	68	Success	12266	1646	35	0
170	16:12:05.081	Place Bets 1-1	Roulette Bet	63	Success	12276	1632	31	0
171	16:12:05.144	Place Bets 1-1	Roulette Bet	63	Success	12262	1638	31	0
172	16:12:05.207	Place Bets 1-1	Roulette Bet	63	Success	12250	1618	31	0
173	16:12:05.271	Place Bets 1-1	Horse Race	166	Success	12253	1583	34	0
174	16:12:05.437	Place Bets 1-1	Horse Bet	71	Success	12262	1649	36	0
175	16:12:05.509	Place Bets 1-1	Horse Bet	69	Success	12266	1649	34	0
176	16:12:05.578	Place Bets 1-1	Horse Bet	68	Success	12262	1659	34	0
177	16:12:05.647	Place Bets 1-1	Horse Bet	68	Success	12276	1669	33	0
178	16:12:05.715	Place Bets 1-1	Horse Bet	67	Success	12262	1645	33	0
179	16:12:05.787	Place Bets 1-1	Send Global Chat Message	67	Success	12200	1617	34	0
180	16:12:05.855	Place Bets 1-1	Send Horse Race Chat Message	65	Success	12212	1589	32	0
181	16:12:05.920	Place Bets 1-1	Get Index	32	Success	11487	227	32	0
182	16:12:05.953	Place Bets 1-1	Login	63	Success	12195	1602	31	0
183	16:12:06.016	Place Bets 1-1	Roulette Bet	63	Success	12280	1470	31	0
184	16:12:06.079	Place Bets 1-1	Roulette Bet	63	Success	12270	1646	31	0
185	16:12:06.142	Place Bets 1-1	Roulette Bet	63	Success	12270	1642	31	0
186	16:12:06.206	Place Bets 1-1	Roulette Bet	63	Success	12302	1652	30	0
187	16:12:06.269	Place Bets 1-1	Roulette Bet	67	Success	12284	1662	33	0
188	16:12:06.336	Place Bets 1-1	Horse Race	65	Success	12240	1583	31	0
189	16:12:06.401	Place Bets 1-1	Horse Bet	67	Success	12260	1647	33	0
190	16:12:06.468	Place Bets 1-1	Horse Bet	67	Success	12264	1657	33	0
191	16:12:06.536	Place Bets 1-1	Horse Bet	66	Success	12278	1655	33	0
192	16:12:06.603	Place Bets 1-1	Horse Bet	65	Success	12282	1685	31	0
193	16:12:06.668	Place Bets 1-1	Horse Bet	68	Success	12262	1653	34	0
194	16:12:06.737	Place Bets 1-1	Send Global Chat Message	66	Success	12212	1607	31	0
195	16:12:06.803	Place Bets 1-1	Send Horse Race Chat Message	66	Success	12194	1589	34	0
196	16:12:06.870	Place Bets 1-1	Get Index	33	Success	11487	227	32	0
197	16:12:06.903	Place Bets 1-1	Login	64	Success	12217	1614	32	0
198	16:12:06.967	Place Bets 1-1	Roulette Bet	64	Success	12282	1488	32	0
199	16:12:07.031	Place Bets 1-1	Roulette Bet	63	Success	12284	1654	31	0
200	16:12:07.094	Place Bets 1-1	Roulette Bet	63	Success	12288	1646	31	0
201	16:12:07.158	Place Bets 1-1	Roulette Bet	62	Success	12288	1666	31	0
202	16:12:07.221	Place Bets 1-1	Roulette Bet	65	Success	12272	1634	32	0
203	16:12:07.289	Place Bets 1-1	Horse Race	66	Success	12236	1579	34	0
204	16:12:07.355	Place Bets 1-1	Horse Bet	64	Success	12282	1655	32	0
205	16:12:07.420	Place Bets 1-1	Horse Bet	63	Success	12264	1663	31	0
206	16:12:07.484	Place Bets 1-1	Horse Bet	63	Success	12258	1657	31	0
207	16:12:07.547	Place Bets 1-1	Horse Bet	64	Success	12272	1665	31	0
208	16:12:07.611	Place Bets 1-1	Horse Bet	64	Success	12254	1647	32	0
209	16:12:07.675	Place Bets 1-1	Send Global Chat Message	63	Success	12228	1621	31	0
210	16:12:07.739	Place Bets 1-1	Send Horse Race Chat Message	64	Success	12198	1585	31	0
211	16:12:07.803	Place Bets 1-1	Get Index	35	Success	11495	227	35	0
212	16:12:07.839	Place Bets 1-1	Login	65	Success	12199	1596	32	0
213	16:12:07.904	Place Bets 1-1	Roulette Bet	65	Success	12262	1486	32	0
214	16:12:07.970	Place Bets 1-1	Roulette Bet	63	Success	12272	1640	30	0
215	16:12:08.034	Place Bets 1-1	Roulette Bet	63	Success	12268	1628	31	0
216	16:12:08.097	Place Bets 1-1	Roulette Bet	65	Success	12284	1636	32	0
217	16:12:08.162	Place Bets 1-1	Roulette Bet	63	Success	12256	1654	31	0
218	16:12:08.225	Place Bets 1-1	Horse Race	63	Success	12244	1573	31	0
219	16:12:08.296	Place Bets 1-1	Horse Bet	67	Success	12258	1637	34	0
220	16:12:08.364	Place Bets 1-1	Horse Bet	62	Success	12272	1671	31	0
221	16:12:08.427	Place Bets 1-1	Horse Bet	65	Success	12256	1641	31	0
222	16:12:08.492	Place Bets 1-1	Horse Bet	65	Success	12296	1671	32	0
223	16:12:08.557	Place Bets 1-1	Horse Bet	67	Success	12276	1679	33	0
224	16:12:08.624	Place Bets 1-1	Send Global Chat Message	67	Success	12208	1621	33	0
225	16:12:08.691	Place Bets 1-1	Send Horse Race Chat Message	67	Success	12212	1585	33	0
226	16:12:08.758	Place Bets 1-1	Get Index	35	Success	11491	227	35	0
227	16:12:08.801	Place Bets 1-1	Login	66	Success	12201	1602	34	0
228	16:12:08.868	Place Bets 1-1	Roulette Bet	66	Success	12260	1482	32	0
229	16:12:08.934	Place Bets 1-1	Roulette Bet	64	Success	12282	1636	32	0
230	16:12:08.998	Place Bets 1-1	Roulette Bet	66	Success	12288	1648	32	0
231	16:12:09.064	Place Bets 1-1	Roulette Bet	67	Success	12290	1654	33	0
232	16:12:09.132	Place Bets 1-1	Roulette Bet	69	Success	12266	1646	36	0
233	16:12:09.202	Place Bets 1-1	Horse Race	69	Success	12214	1561	33	0
234	16:12:09.271	Place Bets 1-1	Horse Bet	70	Success	12266	1637	34	0
235	16:12:09.341	Place Bets 1-1	Horse Bet	64	Success	12260	1655	32	0
236	16:12:09.405	Place Bets 1-1	Horse Bet	64	Success	12276	1659	32	0
237	16:12:09.469	Place Bets 1-1	Horse Bet	63	Success	12246	1667	31	0
238	16:12:09.532	Place Bets 1-1	Horse Bet	64	Success	12266	1631	32	0
239	16:12:09.596	Place Bets 1-1	Send Global Chat Message	64	Success	12200	1617	32	0
240	16:12:09.660	Place Bets 1-1	Send Horse Race Chat Message	63	Success	12206	1585	31	0
241	16:12:09.723	Place Bets 1-1	Get Index	32	Success	11477	227	32	0
242	16:12:09.755	Place Bets 1-1	Login	65	Success	12205	1584	31	0
243	16:12:09.821	Place Bets 1-1	Roulette Bet	69	Success	12276	1494	35	0
244	16:12:09.890	Place Bets 1-1	Roulette Bet	65	Success	12274	1640	32	0
245	16:12:09.956	Place Bets 1-1	Roulette Bet	64	Success	12282	1648	32	0
246	16:12:10.020	Place Bets 1-1	Roulette Bet	68	Success	12280	1656	33	0
247	16:12:10.088	Place Bets 1-1	Roulette Bet	64	Success	12316	1660	32	0
248	16:12:10.152	Place Bets 1-1	Horse Race	65	Success	12238	1599	31	0
249	16:12:10.217	Place Bets 1-1	Horse Bet	67	Success	12246	1627	34	0
250	16:12:10.284	Place Bets 1-1	Horse Bet	74	Success	12278	1653	36	0
251	16:12:10.358	Place Bets 1-1	Horse Bet	70	Success	12270	1673	35	0
252	16:12:10.429	Place Bets 1-1	Horse Bet	71	Success	12260	1663	33	0
253	16:12:10.500	Place Bets 1-1	Horse Bet	65	Success	12248	1643	32	0
254	16:12:10.566	Place Bets 1-1	Send Global Chat Message	63	Success	12194	1595	31	0
255	16:12:10.629	Place Bets 1-1	Send Horse Race Chat Message	62	Success	12192	1577	31	0
256	16:12:10.692	Place Bets 1-1	Get Index	31	Success	11489	227	31	0
257	16:12:10.724	Place Bets 1-1	Login	62	Success	12199	1604	31	0
258	16:12:10.786	Place Bets 1-1	Roulette Bet	67	Success	12266	1480	32	0
259	16:12:10.853	Place Bets 1-1	Roulette Bet	65	Success	12272	1626	33	0
260	16:12:10.918	Place Bets 1-1	Roulette Bet	64	Success	12268	1646	32	0
261	16:12:10.983	Place Bets 1-1	Roulette Bet	63	Success	12300	1642	30	0
262	16:12:11.046	Place Bets 1-1	Roulette Bet	63	Success	12278	1654	31	0
263	16:12:11.109	Place Bets 1-1	Horse Race	64	Success	12232	1581	31	0
264	16:12:11.173	Place Bets 1-1	Horse Bet	66	Success	12270	1639	32	0
265	16:12:11.240	Place Bets 1-1	Horse Bet	63	Success	12290	1673	31	0
266	16:12:11.303	Place Bets 1-1	Horse Bet	67	Success	12264	1673	32	0
267	16:12:11.371	Place Bets 1-1	Horse Bet	62	Success	12256	1655	30	0
268	16:12:11.434	Place Bets 1-1	Horse Bet	63	Success	12272	1655	31	0
269	16:12:11.497	Place Bets 1-1	Send Global Chat Message	65	Success	12182	1613	32	0
270	16:12:11.562	Place Bets 1-1	Send Horse Race Chat Message	63	Success	12198	1567	31	0
271	16:12:11.625	Place Bets 1-1	Get Index	31	Success	11501	227	31	0
272	16:12:11.657	Place Bets 1-1	Login	64	Success	12197	1620	32	0
273	16:12:11.722	Place Bets 1-1	Roulette Bet	69	Success	12286	1478	33	0
274	16:12:11.791	Place Bets 1-1	Roulette Bet	65	Success	12282	1652	32	0
275	16:12:11.856	Place Bets 1-1	Roulette Bet	66	Success	12284	1648	33	0
276	16:12:11.922	Place Bets 1-1	Roulette Bet	64	Success	12296	1658	31	0
277	16:12:11.986	Place Bets 1-1	Roulette Bet	63	Success	12270	1646	31	0
278	16:12:12.050	Place Bets 1-1	Horse Race	62	Success	12236	1583	31	0
279	16:12:12.113	Place Bets 1-1	Horse Bet	63	Success	12264	1637	31	0
280	16:12:12.177	Place Bets 1-1	Horse Bet	66	Success	12272	1673	32	0
281	16:12:12.243	Place Bets 1-1	Horse Bet	67	Success	12272	1649	33	0
282	16:12:12.311	Place Bets 1-1	Horse Bet	70	Success	12250	1659	34	0
283	16:12:12.381	Place Bets 1-1	Horse Bet	68	Success	12280	1657	33	0
284	16:12:12.449	Place Bets 1-1	Send Global Chat Message	67	Success	12202	1621	33	0
285	16:12:12.516	Place Bets 1-1	Send Horse Race Chat Message	67	Success	12216	1575	33	0
286	16:12:12.583	Place Bets 1-1	Get Index	35	Success	11489	227	35	0
287	16:12:12.618	Place Bets 1-1	Login	66	Success	12205	1608	33	0
288	16:12:12.685	Place Bets 1-1	Roulette Bet	66	Success	12274	1478	33	0
289	16:12:12.752	Place Bets 1-1	Roulette Bet	67	Success	12280	1650	33	0
290	16:12:12.826	Place Bets 1-1	Roulette Bet	68	Success	12284	1638	34	0
291	16:12:12.895	Place Bets 1-1	Roulette Bet	66	Success	12302	1676	33	0
292	16:12:12.961	Place Bets 1-1	Roulette Bet	65	Success	12286	1648	32	0
293	16:12:13.026	Place Bets 1-1	Horse Race	71	Success	12250	1583	36	0
294	16:12:13.097	Place Bets 1-1	Horse Bet	65	Success	12276	1655	33	0
295	16:12:13.163	Place Bets 1-1	Horse Bet	63	Success	12268	1673	31	0
296	16:12:13.226	Place Bets 1-1	Horse Bet	63	Success	12292	1689	31	0
297	16:12:13.289	Place Bets 1-1	Horse Bet	67	Success	12272	1671	32	0
298	16:12:13.356	Place Bets 1-1	Horse Bet	67	Success	12258	1653	33	0
299	16:12:13.424	Place Bets 1-1	Send Global Chat Message	67	Success	12184	1595	32	0
300	16:12:13.491	Place Bets 1-1	Send Horse Race Chat Message	67	Success	12200	1581	33	0
