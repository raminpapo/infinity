# Comprehensive Repository Documentation Book

**Repository:** /home/user/infinity
**Commit:** 7dfc5d6765fd3bd160f2d0ee8b6e32f1d1705737
**Generated:** 2025-11-19T04:08:56.716196

---

## Table of Contents

1. [.github](#github)
2. [ISSUE_TEMPLATE](#github-ISSUE_TEMPLATE)
3. [workflows](#github-workflows)
4. [.hooks](#hooks)
5. [benchmark](#benchmark)
6. [common](#benchmark-common)
7. [local_infinity](#benchmark-local_infinity)
8. [fulltext](#benchmark-local_infinity-fulltext)
9. [knn](#benchmark-local_infinity-knn)
10. [sparse](#benchmark-local_infinity-sparse)
11. [remote_infinity](#benchmark-remote_infinity)
12. [client](#client)
13. [cpp](#client-cpp)
14. [test](#client-cpp-test)
15. [cmake](#cmake)
16. [conf](#conf)
17. [example](#example)
18. [ColBERT_reranker_example](#example-ColBERT_reranker_example)
19. [http](#example-http)
20. [gui](#gui)
21. [app](#gui-app)
22. [(dashboard)](#gui-app-(dashboard))
23. [customers](#gui-app-(dashboard)-customers)
24. [database](#gui-app-(dashboard)-database)
25. [[databaseId]](#gui-app-(dashboard)-database-[databaseId])
26. [table](#gui-app-(dashboard)-database-[databaseId]-table)
27. [[tableId]](#gui-app-(dashboard)-database-[databaseId]-table-[tableId])
28. [databases](#gui-app-(dashboard)-databases)
29. [system](#gui-app-(dashboard)-system)
30. [tables](#gui-app-(dashboard)-tables)
31. [[...nextauth]](#gui-app-api-auth-[nextauth])
32. [seed](#gui-app-api-seed)
33. [login](#gui-app-login)
34. [components](#gui-components)
35. [hooks](#gui-components-hooks)
36. [ui](#gui-components-ui)
37. [interface](#gui-interface)
38. [lib](#gui-lib)
39. [constant](#gui-lib-constant)
40. [service](#gui-lib-service)
41. [public](#gui-public)
42. [python](#python)
43. [benchmark](#python-benchmark)
44. [clients](#python-benchmark-clients)
45. [configs](#python-benchmark-configs)
46. [geonames](#python-benchmark-datasets-geonames)
47. [flat_knn](#python-benchmark-flat_knn)
48. [legacy_benchmark](#python-benchmark-legacy_benchmark)
49. [mldr_benchmark](#python-benchmark-mldr_benchmark)
50. [infinity_embedded](#python-infinity_embedded)
51. [local_infinity](#python-infinity_embedded-local_infinity)
52. [infinity_sdk](#python-infinity_sdk)
53. [infinity](#python-infinity_sdk-infinity)
54. [remote_thrift](#python-infinity_sdk-infinity-remote_thrift)
55. [infinity_thrift_rpc](#python-infinity_sdk-infinity-remote_thrift-infinity_thrift_rpc)
56. [parallel_test](#python-parallel_test)
57. [common](#python-parallel_test-common)
58. [restart_test](#python-restart_test)
59. [common](#python-restart_test-common)
60. [test_cluster](#python-test_cluster)
61. [test_pysdk](#python-test_pysdk)
62. [common](#python-test_pysdk-common)
63. [doc](#python-test_pysdk-doc)
64. [Root](#root)
65. [scripts](#scripts)
66. [src](#src)
67. [admin](#src-admin)
68. [bin](#src-bin)
69. [common](#src-common)
70. [analyzer](#src-common-analyzer)
71. [ik](#src-common-analyzer-ik)
72. [stemmer](#src-common-analyzer-stemmer)
73. [memory](#src-common-memory)
74. [simd](#src-common-simd)
75. [utility](#src-common-utility)
76. [embedded_infinity](#src-embedded_infinity)
77. [executor](#src-executor)
78. [expression](#src-executor-expression)
79. [fragment](#src-executor-fragment)
80. [operator](#src-executor-operator)
81. [physical_check](#src-executor-operator-physical_check)
82. [physical_scan](#src-executor-operator-physical_scan)
83. [snapshot](#src-executor-operator-snapshot)
84. [expression](#src-expression)
85. [function](#src-function)
86. [aggregate](#src-function-aggregate)
87. [cast](#src-function-cast)
88. [scalar](#src-function-scalar)
89. [table](#src-function-table)
90. [main](#src-main)
91. [metrics](#src-metrics)
92. [network](#src-network)
93. [http](#src-network-http)
94. [infinity_thrift](#src-network-infinity_thrift)
95. [peer_server_thrift](#src-network-peer_server_thrift)
96. [parser](#src-parser)
97. [definition](#src-parser-definition)
98. [expr](#src-parser-expr)
99. [statement](#src-parser-statement)
100. [extra](#src-parser-statement-extra)
101. [stats](#src-parser-stats)
102. [table_reference](#src-parser-table_reference)
103. [type](#src-parser-type)
104. [complex](#src-parser-type-complex)
105. [datetime](#src-parser-type-datetime)
106. [geo](#src-parser-type-geo)
107. [heterogenous](#src-parser-type-heterogenous)
108. [info](#src-parser-type-info)
109. [number](#src-parser-type-number)
110. [planner](#src-planner)
111. [binder](#src-planner-binder)
112. [bound](#src-planner-bound)
113. [cached_node](#src-planner-cached_node)
114. [node](#src-planner-node)
115. [logical_match_scan](#src-planner-node-logical_match_scan)
116. [optimizer](#src-planner-optimizer)
117. [index_scan](#src-planner-optimizer-index_scan)
118. [subquery](#src-planner-subquery)
119. [scheduler](#src-scheduler)
120. [storage](#src-storage)
121. [bg_task](#src-storage-bg_task)
122. [segment_sealing_tasks](#src-storage-bg_task-segment_sealing_tasks)
123. [buffer](#src-storage-buffer)
124. [file_worker](#src-storage-buffer-file_worker)
125. [catalog](#src-storage-catalog)
126. [meta](#src-storage-catalog-meta)
127. [column_vector](#src-storage-column_vector)
128. [operator](#src-storage-column_vector-operator)
129. [common](#src-storage-common)
130. [compaction](#src-storage-compaction)
131. [definition](#src-storage-definition)
132. [fast_rough_filter](#src-storage-fast_rough_filter)
133. [invertedindex](#src-storage-invertedindex)
134. [common](#src-storage-invertedindex-common)
135. [format](#src-storage-invertedindex-format)
136. [fst](#src-storage-invertedindex-fst)
137. [search](#src-storage-invertedindex-search)
138. [io](#src-storage-io)
139. [knn_index](#src-storage-knn_index)
140. [emvb](#src-storage-knn_index-emvb)
141. [knn_diskann](#src-storage-knn_index-knn_diskann)
142. [inner](#src-storage-knn_index-knn_diskann-inner)
143. [knn_flat](#src-storage-knn_index-knn_flat)
144. [knn_hnsw](#src-storage-knn_index-knn_hnsw)
145. [data_store](#src-storage-knn_index-knn_hnsw-data_store)
146. [knn_ivf](#src-storage-knn_index-knn_ivf)
147. [multivector](#src-storage-knn_index-multivector)
148. [sparse](#src-storage-knn_index-sparse)
149. [entry](#src-storage-meta-entry)
150. [iter](#src-storage-meta-iter)
151. [new_txn](#src-storage-new_txn)
152. [persistence](#src-storage-persistence)
153. [secondary_index](#src-storage-secondary_index)
154. [tracer](#src-storage-tracer)
155. [wal](#src-storage-wal)
156. [unit_test](#src-unit_test)
157. [common](#src-unit_test-common)
158. [analyzer](#src-unit_test-common-analyzer)
159. [utility](#src-unit_test-common-utility)
160. [expression](#src-unit_test-executor-expression)
161. [operator](#src-unit_test-executor-operator)
162. [pipeline](#src-unit_test-executor-pipeline)
163. [aggregate](#src-unit_test-function-aggregate)
164. [cast](#src-unit_test-function-cast)
165. [datetime](#src-unit_test-function-cast-datetime)
166. [decimal](#src-unit_test-function-cast-decimal)
167. [float](#src-unit_test-function-cast-float)
168. [geography](#src-unit_test-function-cast-geography)
169. [integer_cast](#src-unit_test-function-cast-integer_cast)
170. [scalar](#src-unit_test-function-scalar)
171. [infinity_cloud](#src-unit_test-infinity_cloud)
172. [main](#src-unit_test-main)
173. [stats](#src-unit_test-main-stats)
174. [parallel](#src-unit_test-parallel)
175. [parser](#src-unit_test-parser)
176. [type](#src-unit_test-parser-type)
177. [complex](#src-unit_test-parser-type-complex)
178. [datetime](#src-unit_test-parser-type-datetime)
179. [geo](#src-unit_test-parser-type-geo)
180. [heterogeneous](#src-unit_test-parser-type-heterogeneous)
181. [info](#src-unit_test-parser-type-info)
182. [planner](#src-unit_test-planner)
183. [storage](#src-unit_test-storage)
184. [bg_task](#src-unit_test-storage-bg_task)
185. [binary_fuse_filter](#src-unit_test-storage-binary_fuse_filter)
186. [buffer](#src-unit_test-storage-buffer)
187. [column_vector](#src-unit_test-storage-column_vector)
188. [common](#src-unit_test-storage-common)
189. [definition](#src-unit_test-storage-definition)
190. [invertedindex](#src-unit_test-storage-invertedindex)
191. [common](#src-unit_test-storage-invertedindex-common)
192. [format](#src-unit_test-storage-invertedindex-format)
193. [fst](#src-unit_test-storage-invertedindex-fst)
194. [search](#src-unit_test-storage-invertedindex-search)
195. [io](#src-unit_test-storage-io)
196. [emvb_search](#src-unit_test-storage-knnindex-emvb_search)
197. [knn_diskann](#src-unit_test-storage-knnindex-knn_diskann)
198. [knn_flat](#src-unit_test-storage-knnindex-knn_flat)
199. [knn_hnsw](#src-unit_test-storage-knnindex-knn_hnsw)
200. [knn_ivf](#src-unit_test-storage-knnindex-knn_ivf)
201. [knn_sparse](#src-unit_test-storage-knnindex-knn_sparse)
202. [merge_optimize](#src-unit_test-storage-knnindex-merge_optimize)
203. [entry](#src-unit_test-storage-meta-entry)
204. [new_catalog](#src-unit_test-storage-new_catalog)
205. [new_request](#src-unit_test-storage-new_request)
206. [persistence](#src-unit_test-storage-persistence)
207. [secondary_index](#src-unit_test-storage-secondary_index)
208. [tracer](#src-unit_test-storage-tracer)
209. [txn](#src-unit_test-storage-txn)
210. [wal](#src-unit_test-storage-wal)
211. [test_helper](#src-unit_test-test_helper)
212. [third_party](#src-unit_test-third_party)
213. [config](#test-data-config)
214. [test_alter](#test-data-config-restart_test-test_alter)
215. [test_cleanup](#test-data-config-restart_test-test_cleanup)
216. [test_compact](#test-data-config-restart_test-test_compact)
217. [test_drop](#test-data-config-restart_test-test_drop)
218. [test_fulltext](#test-data-config-restart_test-test_fulltext)
219. [test_insert](#test-data-config-restart_test-test_insert)
220. [test_memidx](#test-data-config-restart_test-test_memidx)
221. [test_snapshot](#test-data-config-restart_test-test_snapshot)
222. [csv](#test-data-csv)
223. [test_sparse](#test-data-csv-test_sparse)
224. [fvecs](#test-data-fvecs)
225. [hyrise](#test-data-hyrise)
226. [infinity](#test-data-infinity)
227. [json](#test-data-json)
228. [meta](#test-data-json-meta)
229. [jsonl](#test-data-jsonl)
230. [test_sparse](#test-data-jsonl-test_sparse)
231. [scripts](#test-data-scripts)
232. [tpch](#test-data-tpch)
233. [txt](#test-data-txt)
234. [sql](#test-sql)
235. [config](#test-sql-config)
236. [ddl](#test-sql-ddl)
237. [alter](#test-sql-ddl-alter)
238. [drop](#test-sql-ddl-drop)
239. [index](#test-sql-ddl-index)
240. [schema](#test-sql-ddl-schema)
241. [type](#test-sql-ddl-type)
242. [dml](#test-sql-dml)
243. [cleanup](#test-sql-dml-cleanup)
244. [compact](#test-sql-dml-compact)
245. [delete](#test-sql-dml-delete)
246. [export](#test-sql-dml-export)
247. [import](#test-sql-dml-import)
248. [insert](#test-sql-dml-insert)
249. [mem_index](#test-sql-dml-mem_index)
250. [dql](#test-sql-dql)
251. [aggregate](#test-sql-dql-aggregate)
252. [filter](#test-sql-dql-filter)
253. [fulltext](#test-sql-dql-fulltext)
254. [cast](#test-sql-dql-function-cast)
255. [in](#test-sql-dql-function-in)
256. [index_scan](#test-sql-dql-index_scan)
257. [embedding](#test-sql-dql-knn-embedding)
258. [multivector](#test-sql-dql-knn-multivector)
259. [sparse](#test-sql-dql-knn-sparse)
260. [tensor](#test-sql-dql-knn-tensor)
261. [projection](#test-sql-dql-projection)
262. [rbo_rule](#test-sql-dql-rbo_rule)
263. [result_cache](#test-sql-dql-result_cache)
264. [sort_top](#test-sql-dql-sort_top)
265. [type](#test-sql-dql-type)
266. [unnest](#test-sql-dql-unnest)
267. [explain](#test-sql-explain)
268. [show](#test-sql-show)
269. [snapshot](#test-sql-snapshot)
270. [third_party](#third_party)
271. [base64](#third_party-base64)
272. [include](#third_party-base64-include)
273. [cppjieba](#third_party-cppjieba)
274. [limonp](#third_party-cppjieba-deps-limonp)
275. [limonp](#third_party-cppjieba-deps-limonp-include-limonp)
276. [cppjieba](#third_party-cppjieba-include-cppjieba)
277. [curl](#third_party-curl)
278. [CMake](#third_party-curl-CMake)
279. [Platforms](#third_party-curl-CMake-Platforms)
280. [include](#third_party-curl-include)
281. [curl](#third_party-curl-include-curl)
282. [lib](#third_party-curl-lib)
283. [vauth](#third_party-curl-lib-vauth)
284. [vquic](#third_party-curl-lib-vquic)
285. [vssh](#third_party-curl-lib-vssh)
286. [vtls](#third_party-curl-lib-vtls)
287. [src](#third_party-curl-src)
288. [curlpp](#third_party-curlpp)
289. [curlpp](#third_party-curlpp-include-curlpp)
290. [internal](#third_party-curlpp-include-curlpp-internal)
291. [utilspp](#third_party-curlpp-include-utilspp)
292. [curlpp](#third_party-curlpp-src-curlpp)
293. [internal](#third_party-curlpp-src-curlpp-internal)
294. [darts](#third_party-darts)
295. [eigen-3.4.0](#third_party-eigen-340)
296. [fastpfor](#third_party-fastpfor)
297. [cmake_modules](#third_party-fastpfor-cmake_modules)
298. [headers](#third_party-fastpfor-headers)
299. [src](#third_party-fastpfor-src)
300. [ijma](#third_party-ijma)
301. [include](#third_party-ijma-include)
302. [src](#third_party-ijma-src)
303. [libmecab](#third_party-ijma-src-libmecab)
304. [minio-cpp](#third_party-minio-cpp)
305. [miniocpp](#third_party-minio-cpp-include-miniocpp)
306. [src](#third_party-minio-cpp-src)
307. [mlas](#third_party-mlas)
308. [inc](#third_party-mlas-inc)
309. [lib](#third_party-mlas-lib)
310. [aarch32](#third_party-mlas-lib-aarch32)
311. [aarch64](#third_party-mlas-lib-aarch64)
312. [amd64](#third_party-mlas-lib-amd64)
313. [arm](#third_party-mlas-lib-arm)
314. [arm64](#third_party-mlas-lib-arm64)
315. [arm64ec](#third_party-mlas-lib-arm64ec)
316. [i386](#third_party-mlas-lib-i386)
317. [avx](#third_party-mlas-lib-intrinsics-avx)
318. [avx2](#third_party-mlas-lib-intrinsics-avx2)
319. [avx512](#third_party-mlas-lib-intrinsics-avx512)
320. [loongarch64](#third_party-mlas-lib-loongarch64)
321. [power](#third_party-mlas-lib-power)
322. [scalar](#third_party-mlas-lib-scalar)
323. [wasm_simd](#third_party-mlas-lib-wasm_simd)
324. [x86](#third_party-mlas-lib-x86)
325. [x86_64](#third_party-mlas-lib-x86_64)
326. [newpfor](#third_party-newpfor)
327. [opencc](#third_party-opencc)
328. [dictionary](#third_party-opencc-dictionary)
329. [pgm](#third_party-pgm-include-pgm)
330. [spdlog](#third_party-spdlog)
331. [spdlog](#third_party-spdlog-include-spdlog)
332. [cfg](#third_party-spdlog-include-spdlog-cfg)
333. [details](#third_party-spdlog-include-spdlog-details)
334. [fmt](#third_party-spdlog-include-spdlog-fmt)
335. [bundled](#third_party-spdlog-include-spdlog-fmt-bundled)
336. [sinks](#third_party-spdlog-include-spdlog-sinks)
337. [tomlplusplus](#third_party-tomlplusplus)
338. [xor_singleheader](#third_party-xor_singleheader)
339. [include](#third_party-xor_singleheader-include)
340. [zsv](#third_party-zsv)
341. [include](#third_party-zsv-include)
342. [zsv](#third_party-zsv-include-zsv)
343. [ext](#third_party-zsv-include-zsv-ext)
344. [utils](#third_party-zsv-include-zsv-utils)
345. [emcc](#third_party-zsv-include-zsv-utils-emcc)
346. [win](#third_party-zsv-include-zsv-utils-win)
347. [src](#third_party-zsv-src)
348. [thrift](#thrift)
349. [tools](#tools)
350. [ci_tools](#tools-ci_tools)
351. [generate_util](#tools-generate_util)

---



# .github {#github}

# Documentation: .github

## Overview

This folder contains 2 file(s).

**Path:** `.github`

## Purpose

General purpose directory in the repository.

## Key Files

- [mergify.yml](mergify_yml_docs.md)
- [pull_request_template.md](pull_request_template_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in .github

- `mergify.yml` - See full documentation
- `pull_request_template.md` - See full documentation

---


# ISSUE_TEMPLATE {#github-ISSUE_TEMPLATE}

# Documentation: ISSUE_TEMPLATE

## Overview

This folder contains 5 file(s).

**Path:** `.github/ISSUE_TEMPLATE`

## Purpose

General purpose directory in the repository.

## Key Files

- [bug_report.yml](bug_report_yml_docs.md)
- [feature_request.md](feature_request_md_docs.md)
- [feature_request.yml](feature_request_yml_docs.md)
- [question.yml](question_yml_docs.md)
- [subtask.yml](subtask_yml_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in ISSUE_TEMPLATE

- `bug_report.yml` - See full documentation
- `feature_request.md` - See full documentation
- `feature_request.yml` - See full documentation
- `question.yml` - See full documentation
- `subtask.yml` - See full documentation

---


# workflows {#github-workflows}

# Documentation: workflows

## Overview

This folder contains 3 file(s).

**Path:** `.github/workflows`

## Purpose

General purpose directory in the repository.

## Key Files

- [release.yml](release_yml_docs.md)
- [slow_tests.yml](slow_tests_yml_docs.md)
- [tests.yml](tests_yml_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in workflows

- `release.yml` - See full documentation
- `slow_tests.yml` - See full documentation
- `tests.yml` - See full documentation

---


# .hooks {#hooks}

# Documentation: .hooks

## Overview

This folder contains 1 file(s).

**Path:** `.hooks`

## Purpose

General purpose directory in the repository.

## Key Files

- [pre-commit](pre-commit_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in .hooks

- `pre-commit` - See full documentation

---


# benchmark {#benchmark}

# Documentation: benchmark

## Overview

This folder contains 1 file(s).

**Path:** `benchmark`

## Purpose

General purpose directory in the repository.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in benchmark

- `CMakeLists.txt` - See full documentation

---


# common {#benchmark-common}

# Documentation: common

## Overview

This folder contains 8 file(s).

**Path:** `benchmark/common`

## Purpose

C/C++ source directory.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with multiple diverse file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in common

- `CMakeLists.txt` - See full documentation
- `base_profiler.cpp` - See full documentation
- `base_profiler.h` - See full documentation
- `crc.hpp` - See full documentation
- `mpsc_queue.h` - See full documentation
- `query_profiler.cpp` - See full documentation
- `query_profiler.h` - See full documentation
- `threadutil.h` - See full documentation

---


# local_infinity {#benchmark-local_infinity}

# Documentation: local_infinity

## Overview

This folder contains 2 file(s).

**Path:** `benchmark/local_infinity`

## Purpose

C/C++ source directory.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in local_infinity

- `CMakeLists.txt` - See full documentation
- `infinity_benchmark.cpp` - See full documentation

---


# fulltext {#benchmark-local_infinity-fulltext}

# Documentation: fulltext

## Overview

This folder contains 1 file(s).

**Path:** `benchmark/local_infinity/fulltext`

## Purpose

C/C++ source directory.

## Key Files

- [fulltext_benchmark.cpp](fulltext_benchmark_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in fulltext

- `fulltext_benchmark.cpp` - See full documentation

---


# knn {#benchmark-local_infinity-knn}

# Documentation: knn

## Overview

This folder contains 4 file(s).

**Path:** `benchmark/local_infinity/knn`

## Purpose

C/C++ source directory.

## Key Files

- [hnsw_benchmark.cpp](hnsw_benchmark_cpp_docs.md)
- [hnsw_benchmark_util.h](hnsw_benchmark_util_h_docs.md)
- [knn_import_benchmark.cpp](knn_import_benchmark_cpp_docs.md)
- [knn_query_benchmark.cpp](knn_query_benchmark_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in knn

- `hnsw_benchmark.cpp` - See full documentation
- `hnsw_benchmark_util.h` - See full documentation
- `knn_import_benchmark.cpp` - See full documentation
- `knn_query_benchmark.cpp` - See full documentation

---


# sparse {#benchmark-local_infinity-sparse}

# Documentation: sparse

## Overview

This folder contains 3 file(s).

**Path:** `benchmark/local_infinity/sparse`

## Purpose

C/C++ source directory.

## Key Files

- [bmp_benchmark.cpp](bmp_benchmark_cpp_docs.md)
- [sparse_benchmark.cpp](sparse_benchmark_cpp_docs.md)
- [sparse_benchmark_util.h](sparse_benchmark_util_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in sparse

- `bmp_benchmark.cpp` - See full documentation
- `sparse_benchmark.cpp` - See full documentation
- `sparse_benchmark_util.h` - See full documentation

---


# remote_infinity {#benchmark-remote_infinity}

# Documentation: remote_infinity

## Overview

This folder contains 2 file(s).

**Path:** `benchmark/remote_infinity`

## Purpose

C/C++ source directory.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in remote_infinity

- `CMakeLists.txt` - See full documentation
- `remote_query_benchmark.cpp` - See full documentation

---


# client {#client}

# Documentation: client

## Overview

This folder contains 1 file(s).

**Path:** `client`

## Purpose

General purpose directory in the repository.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in client

- `CMakeLists.txt` - See full documentation

---


# cpp {#client-cpp}

# Documentation: cpp

## Overview

This folder contains 5 file(s).

**Path:** `client/cpp`

## Purpose

C/C++ source directory.

## Key Files

- [README.md](README_md_docs.md)
- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with multiple diverse file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in cpp

- `CMakeLists.txt` - See full documentation
- `README.md` - See full documentation
- `infinity_client.cpp` - See full documentation
- `infinity_client.h` - See full documentation
- `table_info.h` - See full documentation

---


# test {#client-cpp-test}

# Documentation: test

## Overview

This folder contains 1 file(s).

**Path:** `client/cpp/test`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [test_basic.cpp](test_basic_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test

- `test_basic.cpp` - See full documentation

---


# cmake {#cmake}

# Documentation: cmake

## Overview

This folder contains 9 file(s).

**Path:** `cmake`

## Purpose

General purpose directory in the repository.

## Key Files

- [FindLz4.cmake](FindLz4_cmake_docs.md)
- [FindPython.cmake](FindPython_cmake_docs.md)
- [Findjemalloc.cmake](Findjemalloc_cmake_docs.md)
- [rocksdb.cmake](rocksdb_cmake_docs.md)
- [snappy.cmake](snappy_cmake_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in cmake

- `FindLz4.cmake` - See full documentation
- `FindPython.cmake` - See full documentation
- `Findjemalloc.cmake` - See full documentation
- `rocksdb.cmake` - See full documentation
- `snappy.cmake` - See full documentation
- `tbb.cmake` - See full documentation
- `utils.cmake` - See full documentation
- `zlib.cmake` - See full documentation
- `zstd.cmake` - See full documentation

---


# conf {#conf}

# Documentation: conf

## Overview

This folder contains 18 file(s).

**Path:** `conf`

## Purpose

Configuration files for the project.

## Key Files

- [benchmark_conf.toml](benchmark_conf_toml_docs.md)
- [follower.toml](follower_toml_docs.md)
- [infinity.service](infinity_service_docs.md)
- [infinity_conf.toml](infinity_conf_toml_docs.md)
- [infinity_minio_conf.toml](infinity_minio_conf_toml_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in conf

- `benchmark_conf.toml` - See full documentation
- `follower.toml` - See full documentation
- `infinity.service` - See full documentation
- `infinity_conf.toml` - See full documentation
- `infinity_minio_conf.toml` - See full documentation
- `leader.toml` - See full documentation
- `learner.toml` - See full documentation
- `learner2.toml` - See full documentation
- `mock_follower.toml` - See full documentation
- `mock_leader.toml` - See full documentation

*...and 8 more files*

---


# example {#example}

# Documentation: example

## Overview

This folder contains 31 file(s).

**Path:** `example`

## Purpose

Example code and usage demonstrations.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in example

- `README.md` - See full documentation
- `alter_table.py` - See full documentation
- `bmp_index.py` - See full documentation
- `cleanup_example.py` - See full documentation
- `cleanup_example2.py` - See full documentation
- `cleanup_example3.py` - See full documentation
- `cleanup_flush.py` - See full documentation
- `delete_update_data.py` - See full documentation
- `emvb_index.py` - See full documentation
- `export_data.py` - See full documentation

*...and 21 more files*

---


# ColBERT_reranker_example {#example-ColBERT_reranker_example}

# Documentation: ColBERT_reranker_example

## Overview

This folder contains 2 file(s).

**Path:** `example/ColBERT_reranker_example`

## Purpose

Example code and usage demonstrations.

## Key Files

- [helper.py](helper_py_docs.md)
- [test_helper.py](test_helper_py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in ColBERT_reranker_example

- `helper.py` - See full documentation
- `test_helper.py` - See full documentation

---


# http {#example-http}

# Documentation: http

## Overview

This folder contains 23 file(s).

**Path:** `example/http`

## Purpose

General purpose directory in the repository.

## Key Files

- [cluster_admin.sh](cluster_admin_sh_docs.md)
- [create_list_show_database.sh](create_list_show_database_sh_docs.md)
- [create_list_show_index.sh](create_list_show_index_sh_docs.md)
- [create_list_show_table.sh](create_list_show_table_sh_docs.md)
- [delete_update_data.sh](delete_update_data_sh_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in http

- `cluster_admin.sh` - See full documentation
- `create_list_show_database.sh` - See full documentation
- `create_list_show_index.sh` - See full documentation
- `create_list_show_table.sh` - See full documentation
- `delete_update_data.sh` - See full documentation
- `eport_data.sh` - See full documentation
- `filter_data.sh` - See full documentation
- `filter_fulltext_keyword.sh` - See full documentation
- `fulltext_search.sh` - See full documentation
- `fulltext_search_zh.sh` - See full documentation

*...and 13 more files*

---


# gui {#gui}

# Documentation: gui

## Overview

This folder contains 16 file(s).

**Path:** `gui`

## Purpose

JavaScript/TypeScript module directory.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with multiple diverse file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in gui

- `.eslintrc.json` - See full documentation
- `.gitignore` - See full documentation
- `.lintstagedrc.js` - See full documentation
- `.npmrc` - See full documentation
- `.prettierrc` - See full documentation
- `README.md` - See full documentation
- `components.json` - See full documentation
- `copy.js` - See full documentation
- `middleware.ts` - See full documentation
- `next.config.js` - See full documentation

*...and 6 more files*

---


# app {#gui-app}

# Documentation: app

## Overview

This folder contains 4 file(s).

**Path:** `gui/app`

## Purpose

General purpose directory in the repository.

## Key Files

- [error.tsx](error_tsx_docs.md)
- [favicon.ico](favicon_ico_docs.md)
- [globals.css](globals_css_docs.md)
- [layout.tsx](layout_tsx_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in app

- `error.tsx` - See full documentation
- `favicon.ico` - See full documentation
- `globals.css` - See full documentation
- `layout.tsx` - See full documentation

---


# (dashboard) {#gui-app-(dashboard)}

# Documentation: (dashboard)

## Overview

This folder contains 11 file(s).

**Path:** `gui/app/(dashboard)`

## Purpose

JavaScript/TypeScript module directory.

## Key Files

- [actions.ts](actions_ts_docs.md)
- [database-card.tsx](database-card_tsx_docs.md)
- [database-creating-dialog.tsx](database-creating-dialog_tsx_docs.md)
- [database-creating-form.tsx](database-creating-form_tsx_docs.md)
- [error.tsx](error_tsx_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in (dashboard)

- `actions.ts` - See full documentation
- `database-card.tsx` - See full documentation
- `database-creating-dialog.tsx` - See full documentation
- `database-creating-form.tsx` - See full documentation
- `error.tsx` - See full documentation
- `layout.tsx` - See full documentation
- `nav-item.tsx` - See full documentation
- `page.tsx` - See full documentation
- `providers.tsx` - See full documentation
- `search.tsx` - See full documentation

*...and 1 more files*

---


# customers {#gui-app-(dashboard)-customers}

# Documentation: customers

## Overview

This folder contains 1 file(s).

**Path:** `gui/app/(dashboard)/customers`

## Purpose

General purpose directory in the repository.

## Key Files

- [page.tsx](page_tsx_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in customers

- `page.tsx` - See full documentation

---


# database {#gui-app-(dashboard)-database}

# Documentation: database

## Overview

This folder contains 13 file(s).

**Path:** `gui/app/(dashboard)/database`

## Purpose

JavaScript/TypeScript module directory.

## Key Files

- [constants.tsx](constants_tsx_docs.md)
- [hooks.ts](hooks_ts_docs.md)
- [infinity-table.tsx](infinity-table_tsx_docs.md)
- [interface.ts](interface_ts_docs.md)
- [layout.tsx](layout_tsx_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in database

- `constants.tsx` - See full documentation
- `hooks.ts` - See full documentation
- `infinity-table.tsx` - See full documentation
- `interface.ts` - See full documentation
- `layout.tsx` - See full documentation
- `loading.tsx` - See full documentation
- `page.tsx` - See full documentation
- `styles.css` - See full documentation
- `table-column-header.tsx` - See full documentation
- `table-pagination.tsx` - See full documentation

*...and 3 more files*

---


# [databaseId] {#gui-app-(dashboard)-database-[databaseId]}

# Documentation: [databaseId]

## Overview

This folder contains 1 file(s).

**Path:** `gui/app/(dashboard)/database/[databaseId]`

## Purpose

General purpose directory in the repository.

## Key Files

- [page.tsx](page_tsx_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in [databaseId]

- `page.tsx` - See full documentation

---


# table {#gui-app-(dashboard)-database-[databaseId]-table}

# Documentation: table

## Overview

This folder contains 1 file(s).

**Path:** `gui/app/(dashboard)/database/[databaseId]/table`

## Purpose

General purpose directory in the repository.

## Key Files

- [page.tsx](page_tsx_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in table

- `page.tsx` - See full documentation

---


# [tableId] {#gui-app-(dashboard)-database-[databaseId]-table-[tableId]}

# Documentation: [tableId]

## Overview

This folder contains 4 file(s).

**Path:** `gui/app/(dashboard)/database/[databaseId]/table/[tableId]`

## Purpose

General purpose directory in the repository.

## Key Files

- [indexes.tsx](indexes_tsx_docs.md)
- [page.tsx](page_tsx_docs.md)
- [segments.tsx](segments_tsx_docs.md)
- [table-columns.tsx](table-columns_tsx_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in [tableId]

- `indexes.tsx` - See full documentation
- `page.tsx` - See full documentation
- `segments.tsx` - See full documentation
- `table-columns.tsx` - See full documentation

---


# databases {#gui-app-(dashboard)-databases}

# Documentation: databases

## Overview

This folder contains 1 file(s).

**Path:** `gui/app/(dashboard)/databases`

## Purpose

General purpose directory in the repository.

## Key Files

- [page.tsx](page_tsx_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in databases

- `page.tsx` - See full documentation

---


# system {#gui-app-(dashboard)-system}

# Documentation: system

## Overview

This folder contains 1 file(s).

**Path:** `gui/app/(dashboard)/system`

## Purpose

General purpose directory in the repository.

## Key Files

- [page.tsx](page_tsx_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in system

- `page.tsx` - See full documentation

---


# tables {#gui-app-(dashboard)-tables}

# Documentation: tables

## Overview

This folder contains 4 file(s).

**Path:** `gui/app/(dashboard)/tables`

## Purpose

General purpose directory in the repository.

## Key Files

- [context-menu.tsx](context-menu_tsx_docs.md)
- [page.tsx](page_tsx_docs.md)
- [table-creating-dialog.tsx](table-creating-dialog_tsx_docs.md)
- [table-creating-form.tsx](table-creating-form_tsx_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in tables

- `context-menu.tsx` - See full documentation
- `page.tsx` - See full documentation
- `table-creating-dialog.tsx` - See full documentation
- `table-creating-form.tsx` - See full documentation

---


# [...nextauth] {#gui-app-api-auth-[nextauth]}

# Documentation: [...nextauth]

## Overview

This folder contains 1 file(s).

**Path:** `gui/app/api/auth/[...nextauth]`

## Purpose

JavaScript/TypeScript module directory.

## Key Files

- [route.ts](route_ts_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in [...nextauth]

- `route.ts` - See full documentation

---


# seed {#gui-app-api-seed}

# Documentation: seed

## Overview

This folder contains 1 file(s).

**Path:** `gui/app/api/seed`

## Purpose

JavaScript/TypeScript module directory.

## Key Files

- [route.ts](route_ts_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in seed

- `route.ts` - See full documentation

---


# login {#gui-app-login}

# Documentation: login

## Overview

This folder contains 1 file(s).

**Path:** `gui/app/login`

## Purpose

General purpose directory in the repository.

## Key Files

- [page.tsx](page_tsx_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in login

- `page.tsx` - See full documentation

---


# components {#gui-components}

# Documentation: components

## Overview

This folder contains 1 file(s).

**Path:** `gui/components`

## Purpose

General purpose directory in the repository.

## Key Files

- [icons.tsx](icons_tsx_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in components

- `icons.tsx` - See full documentation

---


# hooks {#gui-components-hooks}

# Documentation: hooks

## Overview

This folder contains 1 file(s).

**Path:** `gui/components/hooks`

## Purpose

JavaScript/TypeScript module directory.

## Key Files

- [use-toast.ts](use-toast_ts_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in hooks

- `use-toast.ts` - See full documentation

---


# ui {#gui-components-ui}

# Documentation: ui

## Overview

This folder contains 22 file(s).

**Path:** `gui/components/ui`

## Purpose

General purpose directory in the repository.

## Key Files

- [alert-dialog.tsx](alert-dialog_tsx_docs.md)
- [badge.tsx](badge_tsx_docs.md)
- [breadcrumb.tsx](breadcrumb_tsx_docs.md)
- [button.tsx](button_tsx_docs.md)
- [card.tsx](card_tsx_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in ui

- `alert-dialog.tsx` - See full documentation
- `badge.tsx` - See full documentation
- `breadcrumb.tsx` - See full documentation
- `button.tsx` - See full documentation
- `card.tsx` - See full documentation
- `collapsible.tsx` - See full documentation
- `context-menu.tsx` - See full documentation
- `dialog.tsx` - See full documentation
- `dropdown-menu.tsx` - See full documentation
- `form.tsx` - See full documentation

*...and 12 more files*

---


# interface {#gui-interface}

# Documentation: interface

## Overview

This folder contains 1 file(s).

**Path:** `gui/interface`

## Purpose

JavaScript/TypeScript module directory.

## Key Files

- [api.ts](api_ts_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in interface

- `api.ts` - See full documentation

---


# lib {#gui-lib}

# Documentation: lib

## Overview

This folder contains 6 file(s).

**Path:** `gui/lib`

## Purpose

Library code and dependencies.

## Key Files

- [auth.ts](auth_ts_docs.md)
- [databse-interface.ts](databse-interface_ts_docs.md)
- [hooks.ts](hooks_ts_docs.md)
- [interfaces.ts](interfaces_ts_docs.md)
- [request.ts](request_ts_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in lib

- `auth.ts` - See full documentation
- `databse-interface.ts` - See full documentation
- `hooks.ts` - See full documentation
- `interfaces.ts` - See full documentation
- `request.ts` - See full documentation
- `utils.ts` - See full documentation

---


# constant {#gui-lib-constant}

# Documentation: constant

## Overview

This folder contains 2 file(s).

**Path:** `gui/lib/constant`

## Purpose

JavaScript/TypeScript module directory.

## Key Files

- [api.ts](api_ts_docs.md)
- [common.ts](common_ts_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in constant

- `api.ts` - See full documentation
- `common.ts` - See full documentation

---


# service {#gui-lib-service}

# Documentation: service

## Overview

This folder contains 1 file(s).

**Path:** `gui/lib/service`

## Purpose

JavaScript/TypeScript module directory.

## Key Files

- [index.ts](index_ts_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in service

- `index.ts` - See full documentation

---


# public {#gui-public}

# Documentation: public

## Overview

This folder contains 9 file(s).

**Path:** `gui/public`

## Purpose

General purpose directory in the repository.

## Key Files

- [add.svg](add_svg_docs.md)
- [column.svg](column_svg_docs.md)
- [database.svg](database_svg_docs.md)
- [delete.svg](delete_svg_docs.md)
- [index.svg](index_svg_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in public

- `add.svg` - See full documentation
- `column.svg` - See full documentation
- `database.svg` - See full documentation
- `delete.svg` - See full documentation
- `index.svg` - See full documentation
- `logo.svg` - See full documentation
- `more.svg` - See full documentation
- `segment.svg` - See full documentation
- `table.svg` - See full documentation

---


# python {#python}

# Documentation: python

## Overview

This folder contains 4 file(s).

**Path:** `python`

## Purpose

Python module directory.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in python

- `README.md` - See full documentation
- `infinity_http.py` - See full documentation
- `requirements.txt` - See full documentation
- `run_all_test.py` - See full documentation

---


# benchmark {#python-benchmark}

# Documentation: benchmark

## Overview

This folder contains 8 file(s).

**Path:** `python/benchmark`

## Purpose

Python module directory.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in benchmark

- `README.md` - See full documentation
- `fulltext_import_benchmark.py` - See full documentation
- `generate_queries.py` - See full documentation
- `preprocess_aol_search_log.py` - See full documentation
- `preprocess_aol_search_result.py` - See full documentation
- `preprocess_tantivy_queries.py` - See full documentation
- `requirements.txt` - See full documentation
- `run.py` - See full documentation

---


# clients {#python-benchmark-clients}

# Documentation: clients

## Overview

This folder contains 6 file(s).

**Path:** `python/benchmark/clients`

## Purpose

Python module directory.

## Key Files

- [base_client.py](base_client_py_docs.md)
- [elasticsearch_client.py](elasticsearch_client_py_docs.md)
- [infinity_client.py](infinity_client_py_docs.md)
- [qdrant_client.py](qdrant_client_py_docs.md)
- [quickwit_client.py](quickwit_client_py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in clients

- `base_client.py` - See full documentation
- `elasticsearch_client.py` - See full documentation
- `infinity_client.py` - See full documentation
- `qdrant_client.py` - See full documentation
- `quickwit_client.py` - See full documentation
- `utils.py` - See full documentation

---


# configs {#python-benchmark-configs}

# Documentation: configs

## Overview

This folder contains 18 file(s).

**Path:** `python/benchmark/configs`

## Purpose

Configuration files for the project.

## Key Files

- [elasticsearch_enwiki.json](elasticsearch_enwiki_json_docs.md)
- [elasticsearch_geonames.json](elasticsearch_geonames_json_docs.md)
- [elasticsearch_pmc.json](elasticsearch_pmc_json_docs.md)
- [elasticsearch_sift.json](elasticsearch_sift_json_docs.md)
- [elasticsearch_tantivy.json](elasticsearch_tantivy_json_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in configs

- `elasticsearch_enwiki.json` - See full documentation
- `elasticsearch_geonames.json` - See full documentation
- `elasticsearch_pmc.json` - See full documentation
- `elasticsearch_sift.json` - See full documentation
- `elasticsearch_tantivy.json` - See full documentation
- `infinity_enwiki.json` - See full documentation
- `infinity_geonames.json` - See full documentation
- `infinity_gist.json` - See full documentation
- `infinity_sift.json` - See full documentation
- `infinity_splade.json` - See full documentation

*...and 8 more files*

---


# geonames {#python-benchmark-datasets-geonames}

# Documentation: geonames

## Overview

This folder contains 1 file(s).

**Path:** `python/benchmark/datasets/geonames`

## Purpose

General purpose directory in the repository.

## Key Files

- [operations.json](operations_json_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in geonames

- `operations.json` - See full documentation

---


# flat_knn {#python-benchmark-flat_knn}

# Documentation: flat_knn

## Overview

This folder contains 1 file(s).

**Path:** `python/benchmark/flat_knn`

## Purpose

Python module directory.

## Key Files

- [flat_knn_interactive_benchmark.py](flat_knn_interactive_benchmark_py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in flat_knn

- `flat_knn_interactive_benchmark.py` - See full documentation

---


# legacy_benchmark {#python-benchmark-legacy_benchmark}

# Documentation: legacy_benchmark

## Overview

This folder contains 16 file(s).

**Path:** `python/benchmark/legacy_benchmark`

## Purpose

Python module directory.

## Key Files

- [README.md](README_md_docs.md)
- [__init__.py](__init___py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in legacy_benchmark

- `README.md` - See full documentation
- `__init__.py` - See full documentation
- `fulltext_import_benchmark.py` - See full documentation
- `remote_benchmark_knn.py` - See full documentation
- `remote_benchmark_knn_import.py` - See full documentation
- `remote_benchmark_knn_insert.py` - See full documentation
- `remote_benchmark_milvus.py` - See full documentation
- `remote_benchmark_milvus_import.py` - See full documentation
- `remote_benchmark_milvus_knn.py` - See full documentation
- `remote_benchmark_milvus_knn_import.py` - See full documentation

*...and 6 more files*

---


# mldr_benchmark {#python-benchmark-mldr_benchmark}

# Documentation: mldr_benchmark

## Overview

This folder contains 15 file(s).

**Path:** `python/benchmark/mldr_benchmark`

## Purpose

Python module directory.

## Key Files

- [LICENSE](LICENSE_docs.md)
- [NOTICE](NOTICE_docs.md)
- [evaluate_results.py](evaluate_results_py_docs.md)
- [generate_colbert_embedding.py](generate_colbert_embedding_py_docs.md)
- [generate_dense_embedding.py](generate_dense_embedding_py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in mldr_benchmark

- `LICENSE` - See full documentation
- `NOTICE` - See full documentation
- `evaluate_results.py` - See full documentation
- `generate_colbert_embedding.py` - See full documentation
- `generate_dense_embedding.py` - See full documentation
- `generate_sparse_embedding.py` - See full documentation
- `get_search_colbert_rerank.py` - See full documentation
- `get_search_rrf.py` - See full documentation
- `get_search_weighted_sum.py` - See full documentation
- `insert_data.py` - See full documentation

*...and 5 more files*

---


# infinity_embedded {#python-infinity_embedded}

# Documentation: infinity_embedded

## Overview

This folder contains 8 file(s).

**Path:** `python/infinity_embedded`

## Purpose

Python module directory.

## Key Files

- [index.py](index_py_docs.md)
- [__init__.py](__init___py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in infinity_embedded

- `__init__.py` - See full documentation
- `common.py` - See full documentation
- `db.py` - See full documentation
- `errors.py` - See full documentation
- `index.py` - See full documentation
- `infinity.py` - See full documentation
- `table.py` - See full documentation
- `utils.py` - See full documentation

---


# local_infinity {#python-infinity_embedded-local_infinity}

# Documentation: local_infinity

## Overview

This folder contains 8 file(s).

**Path:** `python/infinity_embedded/local_infinity`

## Purpose

Python module directory.

## Key Files

- [__init__.py](__init___py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in local_infinity

- `__init__.py` - See full documentation
- `client.py` - See full documentation
- `db.py` - See full documentation
- `infinity.py` - See full documentation
- `query_builder.py` - See full documentation
- `table.py` - See full documentation
- `types.py` - See full documentation
- `utils.py` - See full documentation

---


# infinity_sdk {#python-infinity_sdk}

# Documentation: infinity_sdk

## Overview

This folder contains 2 file(s).

**Path:** `python/infinity_sdk`

## Purpose

General purpose directory in the repository.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in infinity_sdk

- `README.md` - See full documentation
- `pyproject.toml` - See full documentation

---


# infinity {#python-infinity_sdk-infinity}

# Documentation: infinity

## Overview

This folder contains 9 file(s).

**Path:** `python/infinity_sdk/infinity`

## Purpose

Python module directory.

## Key Files

- [index.py](index_py_docs.md)
- [__init__.py](__init___py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in infinity

- `__init__.py` - See full documentation
- `common.py` - See full documentation
- `connection_pool.py` - See full documentation
- `db.py` - See full documentation
- `errors.py` - See full documentation
- `index.py` - See full documentation
- `infinity.py` - See full documentation
- `table.py` - See full documentation
- `utils.py` - See full documentation

---


# remote_thrift {#python-infinity_sdk-infinity-remote_thrift}

# Documentation: remote_thrift

## Overview

This folder contains 8 file(s).

**Path:** `python/infinity_sdk/infinity/remote_thrift`

## Purpose

Python module directory.

## Key Files

- [__init__.py](__init___py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in remote_thrift

- `__init__.py` - See full documentation
- `client.py` - See full documentation
- `db.py` - See full documentation
- `infinity.py` - See full documentation
- `query_builder.py` - See full documentation
- `table.py` - See full documentation
- `types.py` - See full documentation
- `utils.py` - See full documentation

---


# infinity_thrift_rpc {#python-infinity_sdk-infinity-remote_thrift-infinity_thrift_rpc}

# Documentation: infinity_thrift_rpc

## Overview

This folder contains 4 file(s).

**Path:** `python/infinity_sdk/infinity/remote_thrift/infinity_thrift_rpc`

## Purpose

Python module directory.

## Key Files

- [__init__.py](__init___py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in infinity_thrift_rpc

- `InfinityService.py` - See full documentation
- `__init__.py` - See full documentation
- `constants.py` - See full documentation
- `ttypes.py` - See full documentation

---


# parallel_test {#python-parallel_test}

# Documentation: parallel_test

## Overview

This folder contains 10 file(s).

**Path:** `python/parallel_test`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [conftest.py](conftest_py_docs.md)
- [test_chaos.py](test_chaos_py_docs.md)
- [test_ddl_and_insert_delete.py](test_ddl_and_insert_delete_py_docs.md)
- [test_ddl_parallel.py](test_ddl_parallel_py_docs.md)
- [test_index_parallel.py](test_index_parallel_py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in parallel_test

- `conftest.py` - See full documentation
- `test_chaos.py` - See full documentation
- `test_ddl_and_insert_delete.py` - See full documentation
- `test_ddl_parallel.py` - See full documentation
- `test_index_parallel.py` - See full documentation
- `test_insert_delete_parallel.py` - See full documentation
- `test_insert_delete_update.py` - See full documentation
- `test_insert_parallel.py` - See full documentation
- `test_sdkbase.py` - See full documentation
- `util.py` - See full documentation

---


# common {#python-parallel_test-common}

# Documentation: common

## Overview

This folder contains 2 file(s).

**Path:** `python/parallel_test/common`

## Purpose

Python module directory.

## Key Files

- [common_type.py](common_type_py_docs.md)
- [common_values.py](common_values_py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in common

- `common_type.py` - See full documentation
- `common_values.py` - See full documentation

---


# restart_test {#python-restart_test}

# Documentation: restart_test

## Overview

This folder contains 17 file(s).

**Path:** `python/restart_test`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [conftest.py](conftest_py_docs.md)
- [infinity_runner.py](infinity_runner_py_docs.md)
- [requirements.txt](requirements_txt_docs.md)
- [restart_timeout.py](restart_timeout_py_docs.md)
- [restart_util.py](restart_util_py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in restart_test

- `conftest.py` - See full documentation
- `infinity_runner.py` - See full documentation
- `requirements.txt` - See full documentation
- `restart_timeout.py` - See full documentation
- `restart_util.py` - See full documentation
- `test_alter.py` - See full documentation
- `test_basic.py` - See full documentation
- `test_cleanup.py` - See full documentation
- `test_compact.py` - See full documentation
- `test_drop.py` - See full documentation

*...and 7 more files*

---


# common {#python-restart_test-common}

# Documentation: common

## Overview

This folder contains 2 file(s).

**Path:** `python/restart_test/common`

## Purpose

Python module directory.

## Key Files

- [common_data.py](common_data_py_docs.md)
- [common_values.py](common_values_py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in common

- `common_data.py` - See full documentation
- `common_values.py` - See full documentation

---


# test_cluster {#python-test_cluster}

# Documentation: test_cluster

## Overview

This folder contains 24 file(s).

**Path:** `python/test_cluster`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test_cluster

- `README.md` - See full documentation
- `common_values.py` - See full documentation
- `conftest.py` - See full documentation
- `database_operations.py` - See full documentation
- `infinity_cluster.py` - See full documentation
- `mocked_infinity_cluster.py` - See full documentation
- `requirements.txt` - See full documentation
- `test_admin.py` - See full documentation
- `test_basic.py` - See full documentation
- `test_cluster_roles.py` - See full documentation

*...and 14 more files*

---


# test_pysdk {#python-test_pysdk}

# Documentation: test_pysdk

## Overview

This folder contains 27 file(s).

**Path:** `python/test_pysdk`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [conftest.py](conftest_py_docs.md)
- [test_alter.py](test_alter_py_docs.md)
- [test_basic.py](test_basic_py_docs.md)
- [test_compact.py](test_compact_py_docs.md)
- [test_condition.py](test_condition_py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test_pysdk

- `conftest.py` - See full documentation
- `test_alter.py` - See full documentation
- `test_basic.py` - See full documentation
- `test_compact.py` - See full documentation
- `test_condition.py` - See full documentation
- `test_config.py` - See full documentation
- `test_connection_pool.py` - See full documentation
- `test_convert.py` - See full documentation
- `test_database.py` - See full documentation
- `test_delete.py` - See full documentation

*...and 17 more files*

---


# common {#python-test_pysdk-common}

# Documentation: common

## Overview

This folder contains 5 file(s).

**Path:** `python/test_pysdk/common`

## Purpose

Python module directory.

## Key Files

- [common_data.py](common_data_py_docs.md)
- [common_index.py](common_index_py_docs.md)
- [common_type.py](common_type_py_docs.md)
- [common_values.py](common_values_py_docs.md)
- [utils.py](utils_py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in common

- `common_data.py` - See full documentation
- `common_index.py` - See full documentation
- `common_type.py` - See full documentation
- `common_values.py` - See full documentation
- `utils.py` - See full documentation

---


# doc {#python-test_pysdk-doc}

# Documentation: doc

## Overview

This folder contains 1 file(s).

**Path:** `python/test_pysdk/doc`

## Purpose

General purpose directory in the repository.

## Key Files

- [pysdk_api_test_document.md](pysdk_api_test_document_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in doc

- `pysdk_api_test_document.md` - See full documentation

---


# Root {#root}

# Documentation: Repository Root

## Overview

This folder contains 13 file(s).

**Path:** `root`

## Purpose

Python module directory.

## Key Files

- [README.md](README_md_docs.md)
- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with multiple diverse file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in Root

- `.clang-format` - See full documentation
- `.gitignore` - See full documentation
- `.tester_env` - See full documentation
- `CMakeLists.txt` - See full documentation
- `CONTRIBUTING.md` - See full documentation
- `LICENSE` - See full documentation
- `README.md` - See full documentation
- `centos7-vault.repo` - See full documentation
- `codecov.yml` - See full documentation
- `pytest.ini` - See full documentation

*...and 3 more files*

---


# scripts {#scripts}

# Documentation: scripts

## Overview

This folder contains 15 file(s).

**Path:** `scripts`

## Purpose

Utility scripts for building, testing, and automation.

## Key Files

- [Dockerfile_infinity](Dockerfile_infinity_docs.md)
- [Dockerfile_infinity_builder_centos7](Dockerfile_infinity_builder_centos7_docs.md)
- [Dockerfile_infinity_builder_opencloudos](Dockerfile_infinity_builder_opencloudos_docs.md)
- [Dockerfile_infinity_builder_rocky8](Dockerfile_infinity_builder_rocky8_docs.md)
- [Dockerfile_infinity_builder_ubuntu20](Dockerfile_infinity_builder_ubuntu20_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with multiple diverse file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in scripts

- `Dockerfile_infinity` - See full documentation
- `Dockerfile_infinity_builder_centos7` - See full documentation
- `Dockerfile_infinity_builder_opencloudos` - See full documentation
- `Dockerfile_infinity_builder_rocky8` - See full documentation
- `Dockerfile_infinity_builder_ubuntu20` - See full documentation
- `Dockerfile_infinity_opencloudos` - See full documentation
- `download_deps_infinity_builder_centos7.sh` - See full documentation
- `download_deps_infinity_builder_rocky8.sh` - See full documentation
- `download_deps_infinity_builder_ubuntu20.sh` - See full documentation
- `epel8-china-mirrors.repo` - See full documentation

*...and 5 more files*

---


# src {#src}

# Documentation: src

## Overview

This folder contains 2 file(s).

**Path:** `src`

## Purpose

Source code directory containing the main implementation.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in src

- `CMakeLists.txt` - See full documentation
- `embedded_infinity_ext.cpp.deprecate` - See full documentation

---


# admin {#src-admin}

# Documentation: admin

## Overview

This folder contains 2 file(s).

**Path:** `src/admin`

## Purpose

C/C++ source directory.

## Key Files

- [admin_executor.cppm](admin_executor_cppm_docs.md)
- [admin_executor_impl.cpp](admin_executor_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in admin

- `admin_executor.cppm` - See full documentation
- `admin_executor_impl.cpp` - See full documentation

---


# bin {#src-bin}

# Documentation: bin

## Overview

This folder contains 4 file(s).

**Path:** `src/bin`

## Purpose

Executable binaries and scripts.

## Key Files

- [compilation_config.cppm.in](compilation_config_cppm_in_docs.md)
- [infinity.cppm](infinity_cppm_docs.md)
- [infinity_core.cppm](infinity_core_cppm_docs.md)
- [infinity_main.cpp](infinity_main_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in bin

- `compilation_config.cppm.in` - See full documentation
- `infinity.cppm` - See full documentation
- `infinity_core.cppm` - See full documentation
- `infinity_main.cpp` - See full documentation

---


# common {#src-common}

# Documentation: common

## Overview

This folder contains 11 file(s).

**Path:** `src/common`

## Purpose

C/C++ source directory.

## Key Files

- [blocking_queue.cppm](blocking_queue_cppm_docs.md)
- [boost.cppm](boost_cppm_docs.md)
- [default_values.cppm](default_values_cppm_docs.md)
- [infinity_type.cppm](infinity_type_cppm_docs.md)
- [python.cppm](python_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in common

- `blocking_queue.cppm` - See full documentation
- `boost.cppm` - See full documentation
- `default_values.cppm` - See full documentation
- `infinity_type.cppm` - See full documentation
- `python.cppm` - See full documentation
- `python_impl.cpp` - See full documentation
- `singleton.cppm` - See full documentation
- `status.cppm` - See full documentation
- `status_impl.cpp` - See full documentation
- `third_party.cppm` - See full documentation

*...and 1 more files*

---


# analyzer {#src-common-analyzer}

# Documentation: analyzer

## Overview

This folder contains 37 file(s).

**Path:** `src/common/analyzer`

## Purpose

C/C++ source directory.

## Key Files

- [analyzer.cppm](analyzer_cppm_docs.md)
- [analyzer_pool.cppm](analyzer_pool_cppm_docs.md)
- [analyzer_pool_impl.cpp](analyzer_pool_impl_cpp_docs.md)
- [chinese_analyzer.cppm](chinese_analyzer_cppm_docs.md)
- [chinese_analyzer_impl.cpp](chinese_analyzer_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in analyzer

- `analyzer.cppm` - See full documentation
- `analyzer_pool.cppm` - See full documentation
- `analyzer_pool_impl.cpp` - See full documentation
- `chinese_analyzer.cppm` - See full documentation
- `chinese_analyzer_impl.cpp` - See full documentation
- `common_analyzer.cppm` - See full documentation
- `common_analyzer_impl.cpp` - See full documentation
- `darts_trie.cppm` - See full documentation
- `darts_trie_impl.cpp` - See full documentation
- `ijma.cppm` - See full documentation

*...and 27 more files*

---


# ik {#src-common-analyzer-ik}

# Documentation: ik

## Overview

This folder contains 26 file(s).

**Path:** `src/common/analyzer/ik`

## Purpose

C/C++ source directory.

## Key Files

- [analyze_context.cppm](analyze_context_cppm_docs.md)
- [analyze_context_impl.cpp](analyze_context_impl_cpp_docs.md)
- [arbitrator.cppm](arbitrator_cppm_docs.md)
- [arbitrator_impl.cpp](arbitrator_impl_cpp_docs.md)
- [character_util.cppm](character_util_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in ik

- `analyze_context.cppm` - See full documentation
- `analyze_context_impl.cpp` - See full documentation
- `arbitrator.cppm` - See full documentation
- `arbitrator_impl.cpp` - See full documentation
- `character_util.cppm` - See full documentation
- `cjk_segmenter.cppm` - See full documentation
- `cjk_segmenter_impl.cpp` - See full documentation
- `cn_quantifier_segmenter.cppm` - See full documentation
- `cn_quantifier_segmenter_impl.cpp` - See full documentation
- `dict.cppm` - See full documentation

*...and 16 more files*

---


# stemmer {#src-common-analyzer-stemmer}

# Documentation: stemmer

## Overview

This folder contains 38 file(s).

**Path:** `src/common/analyzer/stemmer`

## Purpose

C/C++ source directory.

## Key Files

- [api.cpp](api_cpp_docs.md)
- [api.h](api_h_docs.md)
- [header.h](header_h_docs.md)
- [stem_UTF_8_danish.cpp](stem_UTF_8_danish_cpp_docs.md)
- [stem_UTF_8_danish.h](stem_UTF_8_danish_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in stemmer

- `api.cpp` - See full documentation
- `api.h` - See full documentation
- `header.h` - See full documentation
- `stem_UTF_8_danish.cpp` - See full documentation
- `stem_UTF_8_danish.h` - See full documentation
- `stem_UTF_8_dutch.cpp` - See full documentation
- `stem_UTF_8_dutch.h` - See full documentation
- `stem_UTF_8_english.cpp` - See full documentation
- `stem_UTF_8_english.h` - See full documentation
- `stem_UTF_8_finnish.cpp` - See full documentation

*...and 28 more files*

---


# memory {#src-common-memory}

# Documentation: memory

## Overview

This folder contains 4 file(s).

**Path:** `src/common/memory`

## Purpose

C/C++ source directory.

## Key Files

- [byte_slice.cppm](byte_slice_cppm_docs.md)
- [byte_slice_impl.cpp](byte_slice_impl_cpp_docs.md)
- [memory_chunk.cppm](memory_chunk_cppm_docs.md)
- [memory_chunk_impl.cpp](memory_chunk_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in memory

- `byte_slice.cppm` - See full documentation
- `byte_slice_impl.cpp` - See full documentation
- `memory_chunk.cppm` - See full documentation
- `memory_chunk_impl.cpp` - See full documentation

---


# simd {#src-common-simd}

# Documentation: simd

## Overview

This folder contains 20 file(s).

**Path:** `src/common/simd`

## Purpose

C/C++ source directory.

## Key Files

- [NGT_CpuInfo_SimdType.h](NGT_CpuInfo_SimdType_h_docs.md)
- [batch_bm25_simd_funcs.cppm](batch_bm25_simd_funcs_cppm_docs.md)
- [diskann_simd_func.cppm](diskann_simd_func_cppm_docs.md)
- [distance_simd_functions.cppm](distance_simd_functions_cppm_docs.md)
- [distance_simd_functions_impl.cpp](distance_simd_functions_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in simd

- `NGT_CpuInfo_SimdType.h` - See full documentation
- `batch_bm25_simd_funcs.cppm` - See full documentation
- `diskann_simd_func.cppm` - See full documentation
- `distance_simd_functions.cppm` - See full documentation
- `distance_simd_functions_impl.cpp` - See full documentation
- `emvb_simd_funcs.cppm` - See full documentation
- `hnsw_simd_func.cppm` - See full documentation
- `maxsim_simd_funcs.cppm` - See full documentation
- `search_top_1.cppm` - See full documentation
- `search_top_1_sgemm.cppm` - See full documentation

*...and 10 more files*

---


# utility {#src-common-utility}

# Documentation: utility

## Overview

This folder contains 19 file(s).

**Path:** `src/common/utility`

## Purpose

C/C++ source directory.

## Key Files

- [builtin.h](builtin_h_docs.md)
- [crc.cppm](crc_cppm_docs.md)
- [defer_op.cppm](defer_op_cppm_docs.md)
- [exception.cppm](exception_cppm_docs.md)
- [exception_impl.cpp](exception_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in utility

- `builtin.h` - See full documentation
- `crc.cppm` - See full documentation
- `defer_op.cppm` - See full documentation
- `exception.cppm` - See full documentation
- `exception_impl.cpp` - See full documentation
- `radix_sort.cpp` - See full documentation
- `radix_sort.cppm` - See full documentation
- `radix_sort.h` - See full documentation
- `random.cppm` - See full documentation
- `random_impl.cpp` - See full documentation

*...and 9 more files*

---


# embedded_infinity {#src-embedded_infinity}

# Documentation: embedded_infinity

## Overview

This folder contains 3 file(s).

**Path:** `src/embedded_infinity`

## Purpose

Python module directory.

## Key Files

- [__init__.py](__init___py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in embedded_infinity

- `__init__.py` - See full documentation
- `wrap_infinity.cpp.deprecate` - See full documentation
- `wrap_infinity.cppm.deprecate` - See full documentation

---


# executor {#src-executor}

# Documentation: executor

## Overview

This folder contains 16 file(s).

**Path:** `src/executor`

## Purpose

C/C++ source directory.

## Key Files

- [explain_fragment.cppm](explain_fragment_cppm_docs.md)
- [explain_fragment_impl.cpp](explain_fragment_impl_cpp_docs.md)
- [explain_physical_plan.cppm](explain_physical_plan_cppm_docs.md)
- [explain_physical_plan_impl.cpp](explain_physical_plan_impl_cpp_docs.md)
- [fragment_builder.cppm](fragment_builder_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in executor

- `explain_fragment.cppm` - See full documentation
- `explain_fragment_impl.cpp` - See full documentation
- `explain_physical_plan.cppm` - See full documentation
- `explain_physical_plan_impl.cpp` - See full documentation
- `fragment_builder.cppm` - See full documentation
- `fragment_builder_impl.cpp` - See full documentation
- `hash_table.cppm` - See full documentation
- `hash_table_impl.cpp` - See full documentation
- `operator_state.cppm` - See full documentation
- `operator_state_impl.cpp` - See full documentation

*...and 6 more files*

---


# expression {#src-executor-expression}

# Documentation: expression

## Overview

This folder contains 6 file(s).

**Path:** `src/executor/expression`

## Purpose

C/C++ source directory.

## Key Files

- [expression_evaluator.cppm](expression_evaluator_cppm_docs.md)
- [expression_evaluator_impl.cpp](expression_evaluator_impl_cpp_docs.md)
- [expression_selector.cppm](expression_selector_cppm_docs.md)
- [expression_selector_impl.cpp](expression_selector_impl_cpp_docs.md)
- [expression_state.cppm](expression_state_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in expression

- `expression_evaluator.cppm` - See full documentation
- `expression_evaluator_impl.cpp` - See full documentation
- `expression_selector.cppm` - See full documentation
- `expression_selector_impl.cpp` - See full documentation
- `expression_state.cppm` - See full documentation
- `expression_state_impl.cpp` - See full documentation

---


# fragment {#src-executor-fragment}

# Documentation: fragment

## Overview

This folder contains 2 file(s).

**Path:** `src/executor/fragment`

## Purpose

C/C++ source directory.

## Key Files

- [plan_fragment.cppm](plan_fragment_cppm_docs.md)
- [plan_fragment_impl.cpp](plan_fragment_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in fragment

- `plan_fragment.cppm` - See full documentation
- `plan_fragment_impl.cpp` - See full documentation

---


# operator {#src-executor-operator}

# Documentation: operator

## Overview

This folder contains 108 file(s).

**Path:** `src/executor/operator`

## Purpose

C/C++ source directory.

## Key Files

- [physical_aggregate.cppm](physical_aggregate_cppm_docs.md)
- [physical_aggregate_impl.cpp](physical_aggregate_impl_cpp_docs.md)
- [physical_alter.cppm](physical_alter_cppm_docs.md)
- [physical_alter_impl.cpp](physical_alter_impl_cpp_docs.md)
- [physical_command.cppm](physical_command_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in operator

- `physical_aggregate.cppm` - See full documentation
- `physical_aggregate_impl.cpp` - See full documentation
- `physical_alter.cppm` - See full documentation
- `physical_alter_impl.cpp` - See full documentation
- `physical_command.cppm` - See full documentation
- `physical_command_impl.cpp` - See full documentation
- `physical_compact.cppm` - See full documentation
- `physical_compact_impl.cpp` - See full documentation
- `physical_create_collection.cppm` - See full documentation
- `physical_create_collection_impl.cpp` - See full documentation

*...and 98 more files*

---


# physical_check {#src-executor-operator-physical_check}

# Documentation: physical_check

## Overview

This folder contains 2 file(s).

**Path:** `src/executor/operator/physical_check`

## Purpose

C/C++ source directory.

## Key Files

- [physical_check.cppm](physical_check_cppm_docs.md)
- [physical_check_impl.cpp](physical_check_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in physical_check

- `physical_check.cppm` - See full documentation
- `physical_check_impl.cpp` - See full documentation

---


# physical_scan {#src-executor-operator-physical_scan}

# Documentation: physical_scan

## Overview

This folder contains 20 file(s).

**Path:** `src/executor/operator/physical_scan`

## Purpose

C/C++ source directory.

## Key Files

- [physical_filter_scan_base.cppm](physical_filter_scan_base_cppm_docs.md)
- [physical_filter_scan_base_impl.cpp](physical_filter_scan_base_impl_cpp_docs.md)
- [physical_index_scan.cppm](physical_index_scan_cppm_docs.md)
- [physical_index_scan_impl.cpp](physical_index_scan_impl_cpp_docs.md)
- [physical_knn_scan.cppm](physical_knn_scan_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in physical_scan

- `physical_filter_scan_base.cppm` - See full documentation
- `physical_filter_scan_base_impl.cpp` - See full documentation
- `physical_index_scan.cppm` - See full documentation
- `physical_index_scan_impl.cpp` - See full documentation
- `physical_knn_scan.cppm` - See full documentation
- `physical_knn_scan_impl.cpp` - See full documentation
- `physical_match_sparse_scan.cppm` - See full documentation
- `physical_match_sparse_scan_impl.cpp` - See full documentation
- `physical_match_tensor_scan.cppm` - See full documentation
- `physical_match_tensor_scan_impl.cpp` - See full documentation

*...and 10 more files*

---


# snapshot {#src-executor-operator-snapshot}

# Documentation: snapshot

## Overview

This folder contains 6 file(s).

**Path:** `src/executor/operator/snapshot`

## Purpose

C/C++ source directory.

## Key Files

- [database_snapshot_impl.cpp](database_snapshot_impl_cpp_docs.md)
- [snapshot.cppm](snapshot_cppm_docs.md)
- [snapshot_brief.cppm](snapshot_brief_cppm_docs.md)
- [snapshot_brief_impl.cpp](snapshot_brief_impl_cpp_docs.md)
- [snapshot_impl.cpp](snapshot_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in snapshot

- `database_snapshot_impl.cpp` - See full documentation
- `snapshot.cppm` - See full documentation
- `snapshot_brief.cppm` - See full documentation
- `snapshot_brief_impl.cpp` - See full documentation
- `snapshot_impl.cpp` - See full documentation
- `table_snapshot_impl.cpp` - See full documentation

---


# expression {#src-expression}

# Documentation: expression

## Overview

This folder contains 44 file(s).

**Path:** `src/expression`

## Purpose

C/C++ source directory.

## Key Files

- [aggregate_expression.cppm](aggregate_expression_cppm_docs.md)
- [aggregate_expression_impl.cpp](aggregate_expression_impl_cpp_docs.md)
- [base_expression.cppm](base_expression_cppm_docs.md)
- [between_expression.cppm](between_expression_cppm_docs.md)
- [between_expression_impl.cpp](between_expression_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in expression

- `aggregate_expression.cppm` - See full documentation
- `aggregate_expression_impl.cpp` - See full documentation
- `base_expression.cppm` - See full documentation
- `between_expression.cppm` - See full documentation
- `between_expression_impl.cpp` - See full documentation
- `case_expression.cppm` - See full documentation
- `case_expression_impl.cpp` - See full documentation
- `cast_expression.cppm` - See full documentation
- `cast_expression_impl.cpp` - See full documentation
- `column_expression.cppm` - See full documentation

*...and 34 more files*

---


# function {#src-function}

# Documentation: function

## Overview

This folder contains 16 file(s).

**Path:** `src/function`

## Purpose

C/C++ source directory.

## Key Files

- [aggregate_function.cppm](aggregate_function_cppm_docs.md)
- [aggregate_function_impl.cpp](aggregate_function_impl_cpp_docs.md)
- [aggregate_function_set.cppm](aggregate_function_set_cppm_docs.md)
- [aggregate_function_set_impl.cpp](aggregate_function_set_impl_cpp_docs.md)
- [builtin_functions.cppm](builtin_functions_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in function

- `aggregate_function.cppm` - See full documentation
- `aggregate_function_impl.cpp` - See full documentation
- `aggregate_function_set.cppm` - See full documentation
- `aggregate_function_set_impl.cpp` - See full documentation
- `builtin_functions.cppm` - See full documentation
- `builtin_functions_impl.cpp` - See full documentation
- `function.cppm` - See full documentation
- `function_data.cppm` - See full documentation
- `function_set.cppm` - See full documentation
- `function_set_impl.cpp` - See full documentation

*...and 6 more files*

---


# aggregate {#src-function-aggregate}

# Documentation: aggregate

## Overview

This folder contains 12 file(s).

**Path:** `src/function/aggregate`

## Purpose

C/C++ source directory.

## Key Files

- [avg.cppm](avg_cppm_docs.md)
- [avg_impl.cpp](avg_impl_cpp_docs.md)
- [count.cppm](count_cppm_docs.md)
- [count_impl.cpp](count_impl_cpp_docs.md)
- [first.cppm](first_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in aggregate

- `avg.cppm` - See full documentation
- `avg_impl.cpp` - See full documentation
- `count.cppm` - See full documentation
- `count_impl.cpp` - See full documentation
- `first.cppm` - See full documentation
- `first_impl.cpp` - See full documentation
- `max.cppm` - See full documentation
- `max_impl.cpp` - See full documentation
- `min.cppm` - See full documentation
- `min_impl.cpp` - See full documentation

*...and 2 more files*

---


# cast {#src-function-cast}

# Documentation: cast

## Overview

This folder contains 27 file(s).

**Path:** `src/function/cast`

## Purpose

C/C++ source directory.

## Key Files

- [array_cast.cppm](array_cast_cppm_docs.md)
- [array_cast_impl.cpp](array_cast_impl_cpp_docs.md)
- [bitmap_cast.cppm](bitmap_cast_cppm_docs.md)
- [bool_cast.cppm](bool_cast_cppm_docs.md)
- [bound_cast_func.cppm](bound_cast_func_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in cast

- `array_cast.cppm` - See full documentation
- `array_cast_impl.cpp` - See full documentation
- `bitmap_cast.cppm` - See full documentation
- `bool_cast.cppm` - See full documentation
- `bound_cast_func.cppm` - See full documentation
- `cast_function.cppm` - See full documentation
- `cast_function_impl.cpp` - See full documentation
- `cast_table.cppm` - See full documentation
- `cast_table_impl.cpp` - See full documentation
- `column_vector_cast.cppm` - See full documentation

*...and 17 more files*

---


# scalar {#src-function-scalar}

# Documentation: scalar

## Overview

This folder contains 120 file(s).

**Path:** `src/function/scalar`

## Purpose

C/C++ source directory.

## Key Files

- [abs.cppm](abs_cppm_docs.md)
- [abs_impl.cpp](abs_impl_cpp_docs.md)
- [add.cppm](add_cppm_docs.md)
- [add_impl.cpp](add_impl_cpp_docs.md)
- [and.cppm](and_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in scalar

- `abs.cppm` - See full documentation
- `abs_impl.cpp` - See full documentation
- `add.cppm` - See full documentation
- `add_impl.cpp` - See full documentation
- `and.cppm` - See full documentation
- `and_impl.cpp` - See full documentation
- `ceil.cppm` - See full documentation
- `ceil_impl.cpp` - See full documentation
- `century.cppm` - See full documentation
- `century_impl.cpp` - See full documentation

*...and 110 more files*

---


# table {#src-function-table}

# Documentation: table

## Overview

This folder contains 13 file(s).

**Path:** `src/function/table`

## Purpose

C/C++ source directory.

## Key Files

- [compact_state_data.cppm](compact_state_data_cppm_docs.md)
- [compact_state_data_impl.cpp](compact_state_data_impl_cpp_docs.md)
- [create_index_data.cppm](create_index_data_cppm_docs.md)
- [create_index_data_impl.cpp](create_index_data_impl_cpp_docs.md)
- [knn_filter.cppm](knn_filter_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in table

- `compact_state_data.cppm` - See full documentation
- `compact_state_data_impl.cpp` - See full documentation
- `create_index_data.cppm` - See full documentation
- `create_index_data_impl.cpp` - See full documentation
- `knn_filter.cppm` - See full documentation
- `knn_scan_data.cppm` - See full documentation
- `knn_scan_data_impl.cpp` - See full documentation
- `match_sparse_scan_data.cppm` - See full documentation
- `match_tensor_scan_data.cppm` - See full documentation
- `merge_knn_data.cppm` - See full documentation

*...and 3 more files*

---


# main {#src-main}

# Documentation: main

## Overview

This folder contains 28 file(s).

**Path:** `src/main`

## Purpose

C/C++ source directory.

## Key Files

- [cluster_manager.cppm](cluster_manager_cppm_docs.md)
- [cluster_manager_admin_impl.cpp](cluster_manager_admin_impl_cpp_docs.md)
- [cluster_manager_impl.cpp](cluster_manager_impl_cpp_docs.md)
- [cluster_manager_leader_impl.cpp](cluster_manager_leader_impl_cpp_docs.md)
- [cluster_manager_reader_impl.cpp](cluster_manager_reader_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in main

- `cluster_manager.cppm` - See full documentation
- `cluster_manager_admin_impl.cpp` - See full documentation
- `cluster_manager_impl.cpp` - See full documentation
- `cluster_manager_leader_impl.cpp` - See full documentation
- `cluster_manager_reader_impl.cpp` - See full documentation
- `cluster_manager_standalone_impl.cpp` - See full documentation
- `config.cppm` - See full documentation
- `config_impl.cpp` - See full documentation
- `infinity.cppm` - See full documentation
- `infinity_context.cppm` - See full documentation

*...and 18 more files*

---


# metrics {#src-metrics}

# Documentation: metrics

## Overview

This folder contains 2 file(s).

**Path:** `src/metrics`

## Purpose

C/C++ source directory.

## Key Files

- [system_info.cppm](system_info_cppm_docs.md)
- [system_info_impl.cpp](system_info_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in metrics

- `system_info.cppm` - See full documentation
- `system_info_impl.cpp` - See full documentation

---


# network {#src-network}

# Documentation: network

## Overview

This folder contains 30 file(s).

**Path:** `src/network`

## Purpose

C/C++ source directory.

## Key Files

- [buffer_reader.cppm](buffer_reader_cppm_docs.md)
- [buffer_reader_impl.cpp](buffer_reader_impl_cpp_docs.md)
- [buffer_writer.cppm](buffer_writer_cppm_docs.md)
- [buffer_writer_impl.cpp](buffer_writer_impl_cpp_docs.md)
- [connection.cppm](connection_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in network

- `buffer_reader.cppm` - See full documentation
- `buffer_reader_impl.cpp` - See full documentation
- `buffer_writer.cppm` - See full documentation
- `buffer_writer_impl.cpp` - See full documentation
- `connection.cppm` - See full documentation
- `connection_impl.cpp` - See full documentation
- `http_server.cppm` - See full documentation
- `http_server_impl.cpp` - See full documentation
- `infinity_thrift_service.cppm` - See full documentation
- `infinity_thrift_service_impl.cpp` - See full documentation

*...and 20 more files*

---


# http {#src-network-http}

# Documentation: http

## Overview

This folder contains 2 file(s).

**Path:** `src/network/http`

## Purpose

C/C++ source directory.

## Key Files

- [http_search.cppm](http_search_cppm_docs.md)
- [http_search_impl.cpp](http_search_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in http

- `http_search.cppm` - See full documentation
- `http_search_impl.cpp` - See full documentation

---


# infinity_thrift {#src-network-infinity_thrift}

# Documentation: infinity_thrift

## Overview

This folder contains 4 file(s).

**Path:** `src/network/infinity_thrift`

## Purpose

C/C++ source directory.

## Key Files

- [InfinityService.cpp](InfinityService_cpp_docs.md)
- [InfinityService.h](InfinityService_h_docs.md)
- [infinity_types.cpp](infinity_types_cpp_docs.md)
- [infinity_types.h](infinity_types_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in infinity_thrift

- `InfinityService.cpp` - See full documentation
- `InfinityService.h` - See full documentation
- `infinity_types.cpp` - See full documentation
- `infinity_types.h` - See full documentation

---


# peer_server_thrift {#src-network-peer_server_thrift}

# Documentation: peer_server_thrift

## Overview

This folder contains 4 file(s).

**Path:** `src/network/peer_server_thrift`

## Purpose

C/C++ source directory.

## Key Files

- [PeerService.cpp](PeerService_cpp_docs.md)
- [PeerService.h](PeerService_h_docs.md)
- [peer_server_types.cpp](peer_server_types_cpp_docs.md)
- [peer_server_types.h](peer_server_types_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in peer_server_thrift

- `PeerService.cpp` - See full documentation
- `PeerService.h` - See full documentation
- `peer_server_types.cpp` - See full documentation
- `peer_server_types.h` - See full documentation

---


# parser {#src-parser}

# Documentation: parser

## Overview

This folder contains 51 file(s).

**Path:** `src/parser`

## Purpose

C/C++ source directory.

## Key Files

- [main.cpp](main_cpp_docs.md)
- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with multiple diverse file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in parser

- `CMakeLists.txt` - See full documentation
- `base_statement.cpp` - See full documentation
- `base_statement.cppm` - See full documentation
- `base_statement.h` - See full documentation
- `default_value.h` - See full documentation
- `expr_parser.cpp` - See full documentation
- `expr_parser.cppm` - See full documentation
- `expr_parser.h` - See full documentation
- `expression.h` - See full documentation
- `expression_lexer.cpp` - See full documentation

*...and 41 more files*

---


# definition {#src-parser-definition}

# Documentation: definition

## Overview

This folder contains 3 file(s).

**Path:** `src/parser/definition`

## Purpose

C/C++ source directory.

## Key Files

- [column_def.cpp](column_def_cpp_docs.md)
- [column_def.cppm](column_def_cppm_docs.md)
- [column_def.h](column_def_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in definition

- `column_def.cpp` - See full documentation
- `column_def.cppm` - See full documentation
- `column_def.h` - See full documentation

---


# expr {#src-parser-expr}

# Documentation: expr

## Overview

This folder contains 47 file(s).

**Path:** `src/parser/expr`

## Purpose

C/C++ source directory.

## Key Files

- [between_expr.cpp](between_expr_cpp_docs.md)
- [between_expr.cppm](between_expr_cppm_docs.md)
- [between_expr.h](between_expr_h_docs.md)
- [case_expr.cpp](case_expr_cpp_docs.md)
- [case_expr.cppm](case_expr_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in expr

- `between_expr.cpp` - See full documentation
- `between_expr.cppm` - See full documentation
- `between_expr.h` - See full documentation
- `case_expr.cpp` - See full documentation
- `case_expr.cppm` - See full documentation
- `case_expr.h` - See full documentation
- `cast_expr.cpp` - See full documentation
- `cast_expr.cppm` - See full documentation
- `cast_expr.h` - See full documentation
- `column_expr.cpp` - See full documentation

*...and 37 more files*

---


# statement {#src-parser-statement}

# Documentation: statement

## Overview

This folder contains 54 file(s).

**Path:** `src/parser/statement`

## Purpose

C/C++ source directory.

## Key Files

- [admin_statement.cpp](admin_statement_cpp_docs.md)
- [admin_statement.cppm](admin_statement_cppm_docs.md)
- [admin_statement.h](admin_statement_h_docs.md)
- [alter_statement.cpp](alter_statement_cpp_docs.md)
- [alter_statement.cppm](alter_statement_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in statement

- `admin_statement.cpp` - See full documentation
- `admin_statement.cppm` - See full documentation
- `admin_statement.h` - See full documentation
- `alter_statement.cpp` - See full documentation
- `alter_statement.cppm` - See full documentation
- `alter_statement.h` - See full documentation
- `check_statement.cpp` - See full documentation
- `check_statement.cppm` - See full documentation
- `check_statement.h` - See full documentation
- `command_statement.cpp` - See full documentation

*...and 44 more files*

---


# extra {#src-parser-statement-extra}

# Documentation: extra

## Overview

This folder contains 33 file(s).

**Path:** `src/parser/statement/extra`

## Purpose

C/C++ source directory.

## Key Files

- [create_collection_info.cpp](create_collection_info_cpp_docs.md)
- [create_collection_info.cppm](create_collection_info_cppm_docs.md)
- [create_collection_info.h](create_collection_info_h_docs.md)
- [create_index_info.cpp](create_index_info_cpp_docs.md)
- [create_index_info.cppm](create_index_info_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in extra

- `create_collection_info.cpp` - See full documentation
- `create_collection_info.cppm` - See full documentation
- `create_collection_info.h` - See full documentation
- `create_index_info.cpp` - See full documentation
- `create_index_info.cppm` - See full documentation
- `create_index_info.h` - See full documentation
- `create_schema_info.cpp` - See full documentation
- `create_schema_info.cppm` - See full documentation
- `create_schema_info.h` - See full documentation
- `create_table_info.cpp` - See full documentation

*...and 23 more files*

---


# stats {#src-parser-stats}

# Documentation: stats

## Overview

This folder contains 3 file(s).

**Path:** `src/parser/stats`

## Purpose

C/C++ source directory.

## Key Files

- [global_resource_usage.cpp](global_resource_usage_cpp_docs.md)
- [global_resource_usage.cppm](global_resource_usage_cppm_docs.md)
- [global_resource_usage.h](global_resource_usage_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in stats

- `global_resource_usage.cpp` - See full documentation
- `global_resource_usage.cppm` - See full documentation
- `global_resource_usage.h` - See full documentation

---


# table_reference {#src-parser-table_reference}

# Documentation: table_reference

## Overview

This folder contains 15 file(s).

**Path:** `src/parser/table_reference`

## Purpose

C/C++ source directory.

## Key Files

- [base_table_reference.cpp](base_table_reference_cpp_docs.md)
- [base_table_reference.cppm](base_table_reference_cppm_docs.md)
- [base_table_reference.h](base_table_reference_h_docs.md)
- [cross_product_reference.cpp](cross_product_reference_cpp_docs.md)
- [cross_product_reference.cppm](cross_product_reference_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in table_reference

- `base_table_reference.cpp` - See full documentation
- `base_table_reference.cppm` - See full documentation
- `base_table_reference.h` - See full documentation
- `cross_product_reference.cpp` - See full documentation
- `cross_product_reference.cppm` - See full documentation
- `cross_product_reference.h` - See full documentation
- `join_reference.cpp` - See full documentation
- `join_reference.cppm` - See full documentation
- `join_reference.h` - See full documentation
- `subquery_reference.cpp` - See full documentation

*...and 5 more files*

---


# type {#src-parser-type}

# Documentation: type

## Overview

This folder contains 13 file(s).

**Path:** `src/parser/type`

## Purpose

C/C++ source directory.

## Key Files

- [data_type.cpp](data_type_cpp_docs.md)
- [data_type.cppm](data_type_cppm_docs.md)
- [data_type.h](data_type_h_docs.md)
- [internal_types.cppm](internal_types_cppm_docs.md)
- [internal_types.h](internal_types_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in type

- `data_type.cpp` - See full documentation
- `data_type.cppm` - See full documentation
- `data_type.h` - See full documentation
- `internal_types.cppm` - See full documentation
- `internal_types.h` - See full documentation
- `logical_type.cpp` - See full documentation
- `logical_type.cppm` - See full documentation
- `logical_type.h` - See full documentation
- `serialize.cppm` - See full documentation
- `serialize.h` - See full documentation

*...and 3 more files*

---


# complex {#src-parser-type-complex}

# Documentation: complex

## Overview

This folder contains 27 file(s).

**Path:** `src/parser/type/complex`

## Purpose

C/C++ source directory.

## Key Files

- [array_type.cppm](array_type_cppm_docs.md)
- [array_type.h](array_type_h_docs.md)
- [bitmap_type.cpp](bitmap_type_cpp_docs.md)
- [bitmap_type.h](bitmap_type_h_docs.md)
- [blob_type.cpp](blob_type_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in complex

- `array_type.cppm` - See full documentation
- `array_type.h` - See full documentation
- `bitmap_type.cpp` - See full documentation
- `bitmap_type.h` - See full documentation
- `blob_type.cpp` - See full documentation
- `blob_type.h` - See full documentation
- `embedding_type.cpp` - See full documentation
- `embedding_type.cppm` - See full documentation
- `embedding_type.h` - See full documentation
- `multi_vector_type.cppm` - See full documentation

*...and 17 more files*

---


# datetime {#src-parser-type-datetime}

# Documentation: datetime

## Overview

This folder contains 16 file(s).

**Path:** `src/parser/type/datetime`

## Purpose

C/C++ source directory.

## Key Files

- [date_type.cpp](date_type_cpp_docs.md)
- [date_type.h](date_type_h_docs.md)
- [date_type_std.cpp](date_type_std_cpp_docs.md)
- [date_type_std.h](date_type_std_h_docs.md)
- [datetime_type.cpp](datetime_type_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in datetime

- `date_type.cpp` - See full documentation
- `date_type.h` - See full documentation
- `date_type_std.cpp` - See full documentation
- `date_type_std.h` - See full documentation
- `datetime_type.cpp` - See full documentation
- `datetime_type.h` - See full documentation
- `interval_type.cpp` - See full documentation
- `interval_type.h` - See full documentation
- `time_type.cpp` - See full documentation
- `time_type.h` - See full documentation

*...and 6 more files*

---


# geo {#src-parser-type-geo}

# Documentation: geo

## Overview

This folder contains 14 file(s).

**Path:** `src/parser/type/geo`

## Purpose

C/C++ source directory.

## Key Files

- [box_type.cpp](box_type_cpp_docs.md)
- [box_type.h](box_type_h_docs.md)
- [circle_type.cpp](circle_type_cpp_docs.md)
- [circle_type.h](circle_type_h_docs.md)
- [line_segment_type.cpp](line_segment_type_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in geo

- `box_type.cpp` - See full documentation
- `box_type.h` - See full documentation
- `circle_type.cpp` - See full documentation
- `circle_type.h` - See full documentation
- `line_segment_type.cpp` - See full documentation
- `line_segment_type.h` - See full documentation
- `line_type.cpp` - See full documentation
- `line_type.h` - See full documentation
- `path_type.cpp` - See full documentation
- `path_type.h` - See full documentation

*...and 4 more files*

---


# heterogenous {#src-parser-type-heterogenous}

# Documentation: heterogenous

## Overview

This folder contains 19 file(s).

**Path:** `src/parser/type/heterogenous`

## Purpose

C/C++ source directory.

## Key Files

- [array_mixed_type.cpp](array_mixed_type_cpp_docs.md)
- [array_mixed_type.h](array_mixed_type_h_docs.md)
- [base_mixed_type.cpp](base_mixed_type_cpp_docs.md)
- [base_mixed_type.h](base_mixed_type_h_docs.md)
- [float_mixed_type.h](float_mixed_type_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in heterogenous

- `array_mixed_type.cpp` - See full documentation
- `array_mixed_type.h` - See full documentation
- `base_mixed_type.cpp` - See full documentation
- `base_mixed_type.h` - See full documentation
- `float_mixed_type.h` - See full documentation
- `integer_mixed_type.h` - See full documentation
- `long_string_mixed_type.cpp` - See full documentation
- `long_string_mixed_type.h` - See full documentation
- `missing_mixed_type.h` - See full documentation
- `mixed_array_value.h` - See full documentation

*...and 9 more files*

---


# info {#src-parser-type-info}

# Documentation: info

## Overview

This folder contains 15 file(s).

**Path:** `src/parser/type/info`

## Purpose

C/C++ source directory.

## Key Files

- [array_info.cpp](array_info_cpp_docs.md)
- [array_info.cppm](array_info_cppm_docs.md)
- [array_info.h](array_info_h_docs.md)
- [bitmap_info.cpp](bitmap_info_cpp_docs.md)
- [bitmap_info.cppm](bitmap_info_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in info

- `array_info.cpp` - See full documentation
- `array_info.cppm` - See full documentation
- `array_info.h` - See full documentation
- `bitmap_info.cpp` - See full documentation
- `bitmap_info.cppm` - See full documentation
- `bitmap_info.h` - See full documentation
- `decimal_info.cpp` - See full documentation
- `decimal_info.cppm` - See full documentation
- `decimal_info.h` - See full documentation
- `embedding_info.cpp` - See full documentation

*...and 5 more files*

---


# number {#src-parser-type-number}

# Documentation: number

## Overview

This folder contains 7 file(s).

**Path:** `src/parser/type/number`

## Purpose

C/C++ source directory.

## Key Files

- [bfloat16.cppm](bfloat16_cppm_docs.md)
- [bfloat16.h](bfloat16_h_docs.md)
- [decimal_type.cpp](decimal_type_cpp_docs.md)
- [decimal_type.h](decimal_type_h_docs.md)
- [float16.cppm](float16_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in number

- `bfloat16.cppm` - See full documentation
- `bfloat16.h` - See full documentation
- `decimal_type.cpp` - See full documentation
- `decimal_type.h` - See full documentation
- `float16.cppm` - See full documentation
- `float16.h` - See full documentation
- `huge_int.h` - See full documentation

---


# planner {#src-planner}

# Documentation: planner

## Overview

This folder contains 37 file(s).

**Path:** `src/planner`

## Purpose

C/C++ source directory.

## Key Files

- [bind_context.cppm](bind_context_cppm_docs.md)
- [bind_context_impl.cpp](bind_context_impl_cpp_docs.md)
- [binding.cppm](binding_cppm_docs.md)
- [binding_impl.cpp](binding_impl_cpp_docs.md)
- [bound_compact_statement.cppm](bound_compact_statement_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in planner

- `bind_context.cppm` - See full documentation
- `bind_context_impl.cpp` - See full documentation
- `binding.cppm` - See full documentation
- `binding_impl.cpp` - See full documentation
- `bound_compact_statement.cppm` - See full documentation
- `bound_compact_statement_impl.cpp` - See full documentation
- `bound_delete_statement.cppm` - See full documentation
- `bound_delete_statement_impl.cpp` - See full documentation
- `bound_insert_statement.cppm` - See full documentation
- `bound_insert_statement_impl.cpp` - See full documentation

*...and 27 more files*

---


# binder {#src-planner-binder}

# Documentation: binder

## Overview

This folder contains 20 file(s).

**Path:** `src/planner/binder`

## Purpose

Executable binaries and scripts.

## Key Files

- [aggregate_binder.cppm](aggregate_binder_cppm_docs.md)
- [aggregate_binder_impl.cpp](aggregate_binder_impl_cpp_docs.md)
- [bind_alias_proxy.cppm](bind_alias_proxy_cppm_docs.md)
- [bind_alias_proxy_impl.cpp](bind_alias_proxy_impl_cpp_docs.md)
- [group_binder.cppm](group_binder_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in binder

- `aggregate_binder.cppm` - See full documentation
- `aggregate_binder_impl.cpp` - See full documentation
- `bind_alias_proxy.cppm` - See full documentation
- `bind_alias_proxy_impl.cpp` - See full documentation
- `group_binder.cppm` - See full documentation
- `group_binder_impl.cpp` - See full documentation
- `having_binder.cppm` - See full documentation
- `having_binder_impl.cpp` - See full documentation
- `insert_binder.cppm` - See full documentation
- `insert_binder_impl.cpp` - See full documentation

*...and 10 more files*

---


# bound {#src-planner-bound}

# Documentation: bound

## Overview

This folder contains 7 file(s).

**Path:** `src/planner/bound`

## Purpose

C/C++ source directory.

## Key Files

- [base_table_ref.cppm](base_table_ref_cppm_docs.md)
- [base_table_ref_impl.cpp](base_table_ref_impl_cpp_docs.md)
- [cross_product_table_ref.cppm](cross_product_table_ref_cppm_docs.md)
- [dummy_table_ref.cppm](dummy_table_ref_cppm_docs.md)
- [join_table_ref.cppm](join_table_ref_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in bound

- `base_table_ref.cppm` - See full documentation
- `base_table_ref_impl.cpp` - See full documentation
- `cross_product_table_ref.cppm` - See full documentation
- `dummy_table_ref.cppm` - See full documentation
- `join_table_ref.cppm` - See full documentation
- `subquery_table_ref.cppm` - See full documentation
- `table_ref.cppm` - See full documentation

---


# cached_node {#src-planner-cached_node}

# Documentation: cached_node

## Overview

This folder contains 9 file(s).

**Path:** `src/planner/cached_node`

## Purpose

C/C++ source directory.

## Key Files

- [cached_index_scan.cppm](cached_index_scan_cppm_docs.md)
- [cached_index_scan_impl.cpp](cached_index_scan_impl_cpp_docs.md)
- [cached_match.cppm](cached_match_cppm_docs.md)
- [cached_match_impl.cpp](cached_match_impl_cpp_docs.md)
- [cached_match_scan.cppm](cached_match_scan_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in cached_node

- `cached_index_scan.cppm` - See full documentation
- `cached_index_scan_impl.cpp` - See full documentation
- `cached_match.cppm` - See full documentation
- `cached_match_impl.cpp` - See full documentation
- `cached_match_scan.cppm` - See full documentation
- `cached_match_scan_impl.cpp` - See full documentation
- `cached_node_base.cppm` - See full documentation
- `cached_scan_base.cppm` - See full documentation
- `cached_scan_base_impl.cpp` - See full documentation

---


# node {#src-planner-node}

# Documentation: node

## Overview

This folder contains 80 file(s).

**Path:** `src/planner/node`

## Purpose

C/C++ source directory.

## Key Files

- [logical_aggregate.cppm](logical_aggregate_cppm_docs.md)
- [logical_aggregate_impl.cpp](logical_aggregate_impl_cpp_docs.md)
- [logical_alter.cppm](logical_alter_cppm_docs.md)
- [logical_alter_impl.cpp](logical_alter_impl_cpp_docs.md)
- [logical_check.cppm](logical_check_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in node

- `logical_aggregate.cppm` - See full documentation
- `logical_aggregate_impl.cpp` - See full documentation
- `logical_alter.cppm` - See full documentation
- `logical_alter_impl.cpp` - See full documentation
- `logical_check.cppm` - See full documentation
- `logical_check_impl.cpp` - See full documentation
- `logical_command.cppm` - See full documentation
- `logical_command_impl.cpp` - See full documentation
- `logical_compact.cppm` - See full documentation
- `logical_compact_impl.cpp` - See full documentation

*...and 70 more files*

---


# logical_match_scan {#src-planner-node-logical_match_scan}

# Documentation: logical_match_scan

## Overview

This folder contains 6 file(s).

**Path:** `src/planner/node/logical_match_scan`

## Purpose

C/C++ source directory.

## Key Files

- [logical_knn_scan.cppm](logical_knn_scan_cppm_docs.md)
- [logical_match_scan_base.cppm](logical_match_scan_base_cppm_docs.md)
- [logical_match_scan_base_impl.cpp](logical_match_scan_base_impl_cpp_docs.md)
- [logical_match_sparse_scan.cppm](logical_match_sparse_scan_cppm_docs.md)
- [logical_match_tensor_scan.cppm](logical_match_tensor_scan_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in logical_match_scan

- `logical_knn_scan.cppm` - See full documentation
- `logical_match_scan_base.cppm` - See full documentation
- `logical_match_scan_base_impl.cpp` - See full documentation
- `logical_match_sparse_scan.cppm` - See full documentation
- `logical_match_tensor_scan.cppm` - See full documentation
- `logical_match_tensor_scan_impl.cpp` - See full documentation

---


# optimizer {#src-planner-optimizer}

# Documentation: optimizer

## Overview

This folder contains 12 file(s).

**Path:** `src/planner/optimizer`

## Purpose

C/C++ source directory.

## Key Files

- [apply_fast_rough_filter.cppm](apply_fast_rough_filter_cppm_docs.md)
- [apply_fast_rough_filter_impl.cpp](apply_fast_rough_filter_impl_cpp_docs.md)
- [column_pruner.cppm](column_pruner_cppm_docs.md)
- [column_pruner_impl.cpp](column_pruner_impl_cpp_docs.md)
- [column_remapper.cppm](column_remapper_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in optimizer

- `apply_fast_rough_filter.cppm` - See full documentation
- `apply_fast_rough_filter_impl.cpp` - See full documentation
- `column_pruner.cppm` - See full documentation
- `column_pruner_impl.cpp` - See full documentation
- `column_remapper.cppm` - See full documentation
- `column_remapper_impl.cpp` - See full documentation
- `index_scan_builder.cppm` - See full documentation
- `index_scan_builder_impl.cpp` - See full documentation
- `lazy_load.cppm` - See full documentation
- `lazy_load_impl.cpp` - See full documentation

*...and 2 more files*

---


# index_scan {#src-planner-optimizer-index_scan}

# Documentation: index_scan

## Overview

This folder contains 8 file(s).

**Path:** `src/planner/optimizer/index_scan`

## Purpose

C/C++ source directory.

## Key Files

- [filter_expression_push_down.cppm](filter_expression_push_down_cppm_docs.md)
- [filter_expression_push_down_fastroughfilter_impl.cpp](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)
- [filter_expression_push_down_helper.cppm](filter_expression_push_down_helper_cppm_docs.md)
- [filter_expression_push_down_helper_impl.cpp](filter_expression_push_down_helper_impl_cpp_docs.md)
- [filter_expression_push_down_indexscanfilter_impl.cpp](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in index_scan

- `filter_expression_push_down.cppm` - See full documentation
- `filter_expression_push_down_fastroughfilter_impl.cpp` - See full documentation
- `filter_expression_push_down_helper.cppm` - See full documentation
- `filter_expression_push_down_helper_impl.cpp` - See full documentation
- `filter_expression_push_down_indexscanfilter_impl.cpp` - See full documentation
- `index_filter_evaluators.cppm` - See full documentation
- `index_filter_evaluators_impl.cpp` - See full documentation
- `index_filter_expression_info_tree.cppm` - See full documentation

---


# subquery {#src-planner-subquery}

# Documentation: subquery

## Overview

This folder contains 8 file(s).

**Path:** `src/planner/subquery`

## Purpose

C/C++ source directory.

## Key Files

- [correlated_expressions_detector.cppm](correlated_expressions_detector_cppm_docs.md)
- [correlated_expressions_detector_impl.cpp](correlated_expressions_detector_impl_cpp_docs.md)
- [dependent_join_flattener.cppm](dependent_join_flattener_cppm_docs.md)
- [dependent_join_flattener_impl.cpp](dependent_join_flattener_impl_cpp_docs.md)
- [rewrite_correlated_expressions.cppm](rewrite_correlated_expressions_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in subquery

- `correlated_expressions_detector.cppm` - See full documentation
- `correlated_expressions_detector_impl.cpp` - See full documentation
- `dependent_join_flattener.cppm` - See full documentation
- `dependent_join_flattener_impl.cpp` - See full documentation
- `rewrite_correlated_expressions.cppm` - See full documentation
- `rewrite_correlated_expressions_impl.cpp` - See full documentation
- `subquery_unnest.cppm` - See full documentation
- `subquery_unnest_impl.cpp` - See full documentation

---


# scheduler {#src-scheduler}

# Documentation: scheduler

## Overview

This folder contains 9 file(s).

**Path:** `src/scheduler`

## Purpose

C/C++ source directory.

## Key Files

- [fragment_context.cppm](fragment_context_cppm_docs.md)
- [fragment_context_impl.cpp](fragment_context_impl_cpp_docs.md)
- [fragment_data.cppm](fragment_data_cppm_docs.md)
- [fragment_task.cppm](fragment_task_cppm_docs.md)
- [fragment_task_impl.cpp](fragment_task_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in scheduler

- `fragment_context.cppm` - See full documentation
- `fragment_context_impl.cpp` - See full documentation
- `fragment_data.cppm` - See full documentation
- `fragment_task.cppm` - See full documentation
- `fragment_task_impl.cpp` - See full documentation
- `task_result.cppm` - See full documentation
- `task_result_impl.cpp` - See full documentation
- `task_scheduler.cppm` - See full documentation
- `task_scheduler_impl.cpp` - See full documentation

---


# storage {#src-storage}

# Documentation: storage

## Overview

This folder contains 10 file(s).

**Path:** `src/storage`

## Purpose

C/C++ source directory.

## Key Files

- [base_table.cppm](base_table_cppm_docs.md)
- [data_block.cppm](data_block_cppm_docs.md)
- [data_block_impl.cpp](data_block_impl_cpp_docs.md)
- [data_table.cppm](data_table_cppm_docs.md)
- [data_table_impl.cpp](data_table_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in storage

- `base_table.cppm` - See full documentation
- `data_block.cppm` - See full documentation
- `data_block_impl.cpp` - See full documentation
- `data_table.cppm` - See full documentation
- `data_table_impl.cpp` - See full documentation
- `result_cache_manager.cppm` - See full documentation
- `result_cache_manager_impl.cpp` - See full documentation
- `storage.cppm` - See full documentation
- `storage_impl.cpp` - See full documentation
- `view.cppm` - See full documentation

---


# bg_task {#src-storage-bg_task}

# Documentation: bg_task

## Overview

This folder contains 18 file(s).

**Path:** `src/storage/bg_task`

## Purpose

C/C++ source directory.

## Key Files

- [background_process.cppm](background_process_cppm_docs.md)
- [background_process_impl.cpp](background_process_impl_cpp_docs.md)
- [bg_task.cppm](bg_task_cppm_docs.md)
- [bg_task_impl.cpp](bg_task_impl_cpp_docs.md)
- [bg_task_type.cppm](bg_task_type_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in bg_task

- `background_process.cppm` - See full documentation
- `background_process_impl.cpp` - See full documentation
- `bg_task.cppm` - See full documentation
- `bg_task_impl.cpp` - See full documentation
- `bg_task_type.cppm` - See full documentation
- `bg_task_type_impl.cpp` - See full documentation
- `compaction_process.cppm` - See full documentation
- `compaction_process_impl.cpp` - See full documentation
- `dump_index_process.cppm` - See full documentation
- `dump_index_process_impl.cpp` - See full documentation

*...and 8 more files*

---


# segment_sealing_tasks {#src-storage-bg_task-segment_sealing_tasks}

# Documentation: segment_sealing_tasks

## Overview

This folder contains 2 file(s).

**Path:** `src/storage/bg_task/segment_sealing_tasks`

## Purpose

C/C++ source directory.

## Key Files

- [build_fast_rough_filter_task.cppm](build_fast_rough_filter_task_cppm_docs.md)
- [build_fast_rough_filter_task_impl.cpp](build_fast_rough_filter_task_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in segment_sealing_tasks

- `build_fast_rough_filter_task.cppm` - See full documentation
- `build_fast_rough_filter_task_impl.cpp` - See full documentation

---


# buffer {#src-storage-buffer}

# Documentation: buffer

## Overview

This folder contains 6 file(s).

**Path:** `src/storage/buffer`

## Purpose

C/C++ source directory.

## Key Files

- [buffer_handle.cppm](buffer_handle_cppm_docs.md)
- [buffer_handle_impl.cpp](buffer_handle_impl_cpp_docs.md)
- [buffer_manager.cppm](buffer_manager_cppm_docs.md)
- [buffer_manager_impl.cpp](buffer_manager_impl_cpp_docs.md)
- [buffer_obj.cppm](buffer_obj_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in buffer

- `buffer_handle.cppm` - See full documentation
- `buffer_handle_impl.cpp` - See full documentation
- `buffer_manager.cppm` - See full documentation
- `buffer_manager_impl.cpp` - See full documentation
- `buffer_obj.cppm` - See full documentation
- `buffer_obj_impl.cpp` - See full documentation

---


# file_worker {#src-storage-buffer-file_worker}

# Documentation: file_worker

## Overview

This folder contains 22 file(s).

**Path:** `src/storage/buffer/file_worker`

## Purpose

C/C++ source directory.

## Key Files

- [bmp_index_file_worker.cppm](bmp_index_file_worker_cppm_docs.md)
- [bmp_index_file_worker_impl.cpp](bmp_index_file_worker_impl_cpp_docs.md)
- [data_file_worker.cppm](data_file_worker_cppm_docs.md)
- [data_file_worker_impl.cpp](data_file_worker_impl_cpp_docs.md)
- [emvb_index_file_worker.cppm](emvb_index_file_worker_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in file_worker

- `bmp_index_file_worker.cppm` - See full documentation
- `bmp_index_file_worker_impl.cpp` - See full documentation
- `data_file_worker.cppm` - See full documentation
- `data_file_worker_impl.cpp` - See full documentation
- `emvb_index_file_worker.cppm` - See full documentation
- `emvb_index_file_worker_impl.cpp` - See full documentation
- `file_worker.cppm` - See full documentation
- `file_worker_impl.cpp` - See full documentation
- `file_worker_type.cppm` - See full documentation
- `hnsw_file_worker.cppm` - See full documentation

*...and 12 more files*

---


# catalog {#src-storage-catalog}

# Documentation: catalog

## Overview

This folder contains 13 file(s).

**Path:** `src/storage/catalog`

## Purpose

C/C++ source directory.

## Key Files

- [catalog_cache.cppm](catalog_cache_cppm_docs.md)
- [catalog_cache_impl.cpp](catalog_cache_impl_cpp_docs.md)
- [kv_store.cppm](kv_store_cppm_docs.md)
- [kv_store_impl.cpp](kv_store_impl_cpp_docs.md)
- [kv_utility.cppm](kv_utility_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in catalog

- `catalog_cache.cppm` - See full documentation
- `catalog_cache_impl.cpp` - See full documentation
- `kv_store.cppm` - See full documentation
- `kv_store_impl.cpp` - See full documentation
- `kv_utility.cppm` - See full documentation
- `kv_utility_impl.cpp` - See full documentation
- `mem_index.cppm` - See full documentation
- `mem_index_impl.cpp` - See full documentation
- `meta_cache.cppm` - See full documentation
- `meta_cache_impl.cpp` - See full documentation

*...and 3 more files*

---


# meta {#src-storage-catalog-meta}

# Documentation: meta

## Overview

This folder contains 25 file(s).

**Path:** `src/storage/catalog/meta`

## Purpose

C/C++ source directory.

## Key Files

- [block_meta.cppm](block_meta_cppm_docs.md)
- [block_meta_impl.cpp](block_meta_impl_cpp_docs.md)
- [block_version.cppm](block_version_cppm_docs.md)
- [block_version_impl.cpp](block_version_impl_cpp_docs.md)
- [catalog_meta.cppm](catalog_meta_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in meta

- `block_meta.cppm` - See full documentation
- `block_meta_impl.cpp` - See full documentation
- `block_version.cppm` - See full documentation
- `block_version_impl.cpp` - See full documentation
- `catalog_meta.cppm` - See full documentation
- `catalog_meta_impl.cpp` - See full documentation
- `chunk_index_meta.cppm` - See full documentation
- `chunk_index_meta_impl.cpp` - See full documentation
- `column_meta.cppm` - See full documentation
- `column_meta_impl.cpp` - See full documentation

*...and 15 more files*

---


# column_vector {#src-storage-column_vector}

# Documentation: column_vector

## Overview

This folder contains 12 file(s).

**Path:** `src/storage/column_vector`

## Purpose

C/C++ source directory.

## Key Files

- [allocator.cppm](allocator_cppm_docs.md)
- [column_vector.cppm](column_vector_cppm_docs.md)
- [column_vector_impl.cpp](column_vector_impl_cpp_docs.md)
- [null_value.cppm](null_value_cppm_docs.md)
- [selection.cppm](selection_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in column_vector

- `allocator.cppm` - See full documentation
- `column_vector.cppm` - See full documentation
- `column_vector_impl.cpp` - See full documentation
- `null_value.cppm` - See full documentation
- `selection.cppm` - See full documentation
- `value.cppm` - See full documentation
- `value_impl.cpp` - See full documentation
- `var_buffer.cppm` - See full documentation
- `var_buffer_impl.cpp` - See full documentation
- `vector_buffer.cppm` - See full documentation

*...and 2 more files*

---


# operator {#src-storage-column_vector-operator}

# Documentation: operator

## Overview

This folder contains 5 file(s).

**Path:** `src/storage/column_vector/operator`

## Purpose

General purpose directory in the repository.

## Key Files

- [binary_operator.cppm](binary_operator_cppm_docs.md)
- [embedding_unary_operator.cppm](embedding_unary_operator_cppm_docs.md)
- [nullary_operation.cppm](nullary_operation_cppm_docs.md)
- [ternary_operator.cppm](ternary_operator_cppm_docs.md)
- [unary_operator.cppm](unary_operator_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in operator

- `binary_operator.cppm` - See full documentation
- `embedding_unary_operator.cppm` - See full documentation
- `nullary_operation.cppm` - See full documentation
- `ternary_operator.cppm` - See full documentation
- `unary_operator.cppm` - See full documentation

---


# common {#src-storage-common}

# Documentation: common

## Overview

This folder contains 19 file(s).

**Path:** `src/storage/common`

## Purpose

C/C++ source directory.

## Key Files

- [block_index.cppm](block_index_cppm_docs.md)
- [block_index_impl.cpp](block_index_impl_cpp_docs.md)
- [croaring.cppm](croaring_cppm_docs.md)
- [database_detail.cppm](database_detail_cppm_docs.md)
- [fastpfor.cppm](fastpfor_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in common

- `block_index.cppm` - See full documentation
- `block_index_impl.cpp` - See full documentation
- `croaring.cppm` - See full documentation
- `database_detail.cppm` - See full documentation
- `fastpfor.cppm` - See full documentation
- `fastpfor_impl.cpp` - See full documentation
- `global_block_id.cppm` - See full documentation
- `int_encoder.cppm` - See full documentation
- `kv_code.cppm` - See full documentation
- `kv_code_impl.cpp` - See full documentation

*...and 9 more files*

---


# compaction {#src-storage-compaction}

# Documentation: compaction

## Overview

This folder contains 2 file(s).

**Path:** `src/storage/compaction`

## Purpose

C/C++ source directory.

## Key Files

- [new_compaction_alg.cppm](new_compaction_alg_cppm_docs.md)
- [new_compaction_alg_impl.cpp](new_compaction_alg_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in compaction

- `new_compaction_alg.cppm` - See full documentation
- `new_compaction_alg_impl.cpp` - See full documentation

---


# definition {#src-storage-definition}

# Documentation: definition

## Overview

This folder contains 18 file(s).

**Path:** `src/storage/definition`

## Purpose

C/C++ source directory.

## Key Files

- [index_base.cppm](index_base_cppm_docs.md)
- [index_base_impl.cpp](index_base_impl_cpp_docs.md)
- [index_bmp.cppm](index_bmp_cppm_docs.md)
- [index_bmp_impl.cpp](index_bmp_impl_cpp_docs.md)
- [index_diskann.cppm](index_diskann_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in definition

- `index_base.cppm` - See full documentation
- `index_base_impl.cpp` - See full documentation
- `index_bmp.cppm` - See full documentation
- `index_bmp_impl.cpp` - See full documentation
- `index_diskann.cppm` - See full documentation
- `index_diskann_impl.cpp` - See full documentation
- `index_emvb.cppm` - See full documentation
- `index_emvb_impl.cpp` - See full documentation
- `index_full_text.cppm` - See full documentation
- `index_full_text_impl.cpp` - See full documentation

*...and 8 more files*

---


# fast_rough_filter {#src-storage-fast_rough_filter}

# Documentation: fast_rough_filter

## Overview

This folder contains 8 file(s).

**Path:** `src/storage/fast_rough_filter`

## Purpose

C/C++ source directory.

## Key Files

- [binary_fuse_filter.cppm](binary_fuse_filter_cppm_docs.md)
- [fast_rough_filter.cppm](fast_rough_filter_cppm_docs.md)
- [fast_rough_filter_impl.cpp](fast_rough_filter_impl_cpp_docs.md)
- [filter_value_type_classification.cppm](filter_value_type_classification_cppm_docs.md)
- [min_max_data_filter.cppm](min_max_data_filter_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in fast_rough_filter

- `binary_fuse_filter.cppm` - See full documentation
- `fast_rough_filter.cppm` - See full documentation
- `fast_rough_filter_impl.cpp` - See full documentation
- `filter_value_type_classification.cppm` - See full documentation
- `min_max_data_filter.cppm` - See full documentation
- `min_max_data_filter_impl.cpp` - See full documentation
- `probabilistic_data_filter.cppm` - See full documentation
- `probabilistic_data_filter_impl.cpp` - See full documentation

---


# invertedindex {#src-storage-invertedindex}

# Documentation: invertedindex

## Overview

This folder contains 37 file(s).

**Path:** `src/storage/invertedindex`

## Purpose

C/C++ source directory.

## Key Files

- [column_index_iterator.cppm](column_index_iterator_cppm_docs.md)
- [column_index_iterator_impl.cpp](column_index_iterator_impl_cpp_docs.md)
- [column_index_merger.cppm](column_index_merger_cppm_docs.md)
- [column_index_merger_impl.cpp](column_index_merger_impl_cpp_docs.md)
- [column_index_reader.cppm](column_index_reader_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in invertedindex

- `column_index_iterator.cppm` - See full documentation
- `column_index_iterator_impl.cpp` - See full documentation
- `column_index_merger.cppm` - See full documentation
- `column_index_merger_impl.cpp` - See full documentation
- `column_index_reader.cppm` - See full documentation
- `column_index_reader_impl.cpp` - See full documentation
- `column_inverter.cppm` - See full documentation
- `column_inverter_impl.cpp` - See full documentation
- `dict_reader.cppm` - See full documentation
- `dict_reader_impl.cpp` - See full documentation

*...and 27 more files*

---


# common {#src-storage-invertedindex-common}

# Documentation: common

## Overview

This folder contains 12 file(s).

**Path:** `src/storage/invertedindex/common`

## Purpose

C/C++ source directory.

## Key Files

- [aho_corasick.cppm](aho_corasick_cppm_docs.md)
- [aho_corasick_impl.cpp](aho_corasick_impl_cpp_docs.md)
- [buf_writer.cppm](buf_writer_cppm_docs.md)
- [darts.cppm](darts_cppm_docs.md)
- [external_sort_merger.cppm](external_sort_merger_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in common

- `aho_corasick.cppm` - See full documentation
- `aho_corasick_impl.cpp` - See full documentation
- `buf_writer.cppm` - See full documentation
- `darts.cppm` - See full documentation
- `external_sort_merger.cppm` - See full documentation
- `external_sort_merger_impl.cpp` - See full documentation
- `loser_tree.cppm` - See full documentation
- `map_with_lock.cppm` - See full documentation
- `mmap.cppm` - See full documentation
- `priority_queue.cppm` - See full documentation

*...and 2 more files*

---


# format {#src-storage-invertedindex-format}

# Documentation: format

## Overview

This folder contains 36 file(s).

**Path:** `src/storage/invertedindex/format`

## Purpose

C/C++ source directory.

## Key Files

- [doc_list_encoder.cppm](doc_list_encoder_cppm_docs.md)
- [doc_list_encoder_impl.cpp](doc_list_encoder_impl_cpp_docs.md)
- [doc_list_format_option.cppm](doc_list_format_option_cppm_docs.md)
- [flush_info.cppm](flush_info_cppm_docs.md)
- [in_doc_pos_state.cppm](in_doc_pos_state_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in format

- `doc_list_encoder.cppm` - See full documentation
- `doc_list_encoder_impl.cpp` - See full documentation
- `doc_list_format_option.cppm` - See full documentation
- `flush_info.cppm` - See full documentation
- `in_doc_pos_state.cppm` - See full documentation
- `in_doc_pos_state_impl.cpp` - See full documentation
- `index_decoder.cppm` - See full documentation
- `inmem_doc_list_decoder.cppm` - See full documentation
- `inmem_doc_list_decoder_impl.cpp` - See full documentation
- `inmem_position_list_decoder.cppm` - See full documentation

*...and 26 more files*

---


# fst {#src-storage-invertedindex-fst}

# Documentation: fst

## Overview

This folder contains 9 file(s).

**Path:** `src/storage/invertedindex/fst`

## Purpose

C/C++ source directory.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in fst

- `README.md` - See full documentation
- `build.cppm` - See full documentation
- `build_impl.cpp` - See full documentation
- `bytes.cppm` - See full documentation
- `common_inputs.cppm` - See full documentation
- `fst.cppm` - See full documentation
- `node.cppm` - See full documentation
- `registry.cppm` - See full documentation
- `writer.cppm` - See full documentation

---


# search {#src-storage-invertedindex-search}

# Documentation: search

## Overview

This folder contains 46 file(s).

**Path:** `src/storage/invertedindex/search`

## Purpose

C/C++ source directory.

## Key Files

- [and_iterator.cppm](and_iterator_cppm_docs.md)
- [and_iterator_impl.cpp](and_iterator_impl_cpp_docs.md)
- [and_not_iterator.cppm](and_not_iterator_cppm_docs.md)
- [and_not_iterator_impl.cpp](and_not_iterator_impl_cpp_docs.md)
- [batch_or_iterator.cppm](batch_or_iterator_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in search

- `and_iterator.cppm` - See full documentation
- `and_iterator_impl.cpp` - See full documentation
- `and_not_iterator.cppm` - See full documentation
- `and_not_iterator_impl.cpp` - See full documentation
- `batch_or_iterator.cppm` - See full documentation
- `batch_or_iterator_impl.cpp` - See full documentation
- `blockmax_leaf_iterator.cppm` - See full documentation
- `blockmax_wand_iterator.cppm` - See full documentation
- `blockmax_wand_iterator_impl.cpp` - See full documentation
- `bm25_ranker.cppm` - See full documentation

*...and 36 more files*

---


# io {#src-storage-io}

# Documentation: io

## Overview

This folder contains 20 file(s).

**Path:** `src/storage/io`

## Purpose

C/C++ source directory.

## Key Files

- [byte_slice_reader.cppm](byte_slice_reader_cppm_docs.md)
- [byte_slice_reader_impl.cpp](byte_slice_reader_impl_cpp_docs.md)
- [byte_slice_writer.cppm](byte_slice_writer_cppm_docs.md)
- [byte_slice_writer_impl.cpp](byte_slice_writer_impl_cpp_docs.md)
- [file_reader.cppm](file_reader_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in io

- `byte_slice_reader.cppm` - See full documentation
- `byte_slice_reader_impl.cpp` - See full documentation
- `byte_slice_writer.cppm` - See full documentation
- `byte_slice_writer_impl.cpp` - See full documentation
- `file_reader.cppm` - See full documentation
- `file_reader_impl.cpp` - See full documentation
- `file_writer.cppm` - See full documentation
- `file_writer_impl.cpp` - See full documentation
- `local_file_handle.cppm` - See full documentation
- `local_file_handle_impl.cpp` - See full documentation

*...and 10 more files*

---


# knn_index {#src-storage-knn_index}

# Documentation: knn_index

## Overview

This folder contains 6 file(s).

**Path:** `src/storage/knn_index`

## Purpose

C/C++ source directory.

## Key Files

- [knn_distance.cppm](knn_distance_cppm_docs.md)
- [merge_knn.cppm](merge_knn_cppm_docs.md)
- [merge_knn_impl.cpp](merge_knn_impl_cpp_docs.md)
- [mlas_matrix_multiply.cppm](mlas_matrix_multiply_cppm_docs.md)
- [mlas_matrix_multiply_impl.cpp](mlas_matrix_multiply_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in knn_index

- `knn_distance.cppm` - See full documentation
- `merge_knn.cppm` - See full documentation
- `merge_knn_impl.cpp` - See full documentation
- `mlas_matrix_multiply.cppm` - See full documentation
- `mlas_matrix_multiply_impl.cpp` - See full documentation
- `result_handler.cppm` - See full documentation

---


# emvb {#src-storage-knn_index-emvb}

# Documentation: emvb

## Overview

This folder contains 13 file(s).

**Path:** `src/storage/knn_index/emvb`

## Purpose

C/C++ source directory.

## Key Files

- [eigen_svd.cppm](eigen_svd_cppm_docs.md)
- [eigen_svd_impl.cpp](eigen_svd_impl_cpp_docs.md)
- [emvb_index.cppm](emvb_index_cppm_docs.md)
- [emvb_index_impl.cpp](emvb_index_impl_cpp_docs.md)
- [emvb_index_in_mem.cppm](emvb_index_in_mem_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in emvb

- `eigen_svd.cppm` - See full documentation
- `eigen_svd_impl.cpp` - See full documentation
- `emvb_index.cppm` - See full documentation
- `emvb_index_impl.cpp` - See full documentation
- `emvb_index_in_mem.cppm` - See full documentation
- `emvb_index_in_mem_impl.cpp` - See full documentation
- `emvb_result_handler.cppm` - See full documentation
- `emvb_search.cppm` - See full documentation
- `emvb_search_impl.cpp` - See full documentation
- `emvb_shared_vec.cppm` - See full documentation

*...and 3 more files*

---


# knn_diskann {#src-storage-knn_index-knn_diskann}

# Documentation: knn_diskann

## Overview

This folder contains 6 file(s).

**Path:** `src/storage/knn_index/knn_diskann`

## Purpose

General purpose directory in the repository.

## Key Files

- [diskann_dist_func.cppm](diskann_dist_func_cppm_docs.md)
- [diskann_index_data.cppm](diskann_index_data_cppm_docs.md)
- [diskann_partition_and_pq.cppm](diskann_partition_and_pq_cppm_docs.md)
- [knn_diskann.cppm](knn_diskann_cppm_docs.md)
- [pq_flash_index.cppm](pq_flash_index_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in knn_diskann

- `diskann_dist_func.cppm` - See full documentation
- `diskann_index_data.cppm` - See full documentation
- `diskann_partition_and_pq.cppm` - See full documentation
- `knn_diskann.cppm` - See full documentation
- `pq_flash_index.cppm` - See full documentation
- `vamana_alg.cppm` - See full documentation

---


# inner {#src-storage-knn_index-knn_diskann-inner}

# Documentation: inner

## Overview

This folder contains 3 file(s).

**Path:** `src/storage/knn_index/knn_diskann/inner`

## Purpose

General purpose directory in the repository.

## Key Files

- [diskann_mem_data_store.cppm](diskann_mem_data_store_cppm_docs.md)
- [diskann_mem_graph_store.cppm](diskann_mem_graph_store_cppm_docs.md)
- [diskann_utils.cppm](diskann_utils_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in inner

- `diskann_mem_data_store.cppm` - See full documentation
- `diskann_mem_graph_store.cppm` - See full documentation
- `diskann_utils.cppm` - See full documentation

---


# knn_flat {#src-storage-knn_index-knn_flat}

# Documentation: knn_flat

## Overview

This folder contains 11 file(s).

**Path:** `src/storage/knn_index/knn_flat`

## Purpose

General purpose directory in the repository.

## Key Files

- [knn_flat_cos.cppm](knn_flat_cos_cppm_docs.md)
- [knn_flat_ip.cppm](knn_flat_ip_cppm_docs.md)
- [knn_flat_ip_blas.cppm](knn_flat_ip_blas_cppm_docs.md)
- [knn_flat_ip_blas_reservoir.cppm](knn_flat_ip_blas_reservoir_cppm_docs.md)
- [knn_flat_ip_reservoir.cppm](knn_flat_ip_reservoir_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in knn_flat

- `knn_flat_cos.cppm` - See full documentation
- `knn_flat_ip.cppm` - See full documentation
- `knn_flat_ip_blas.cppm` - See full documentation
- `knn_flat_ip_blas_reservoir.cppm` - See full documentation
- `knn_flat_ip_reservoir.cppm` - See full documentation
- `knn_flat_l2.cppm` - See full documentation
- `knn_flat_l2_blas.cppm` - See full documentation
- `knn_flat_l2_blas_reservoir.cppm` - See full documentation
- `knn_flat_l2_reservoir.cppm` - See full documentation
- `knn_flat_l2_top1.cppm` - See full documentation

*...and 1 more files*

---


# knn_hnsw {#src-storage-knn_index-knn_hnsw}

# Documentation: knn_hnsw

## Overview

This folder contains 11 file(s).

**Path:** `src/storage/knn_index/knn_hnsw`

## Purpose

C/C++ source directory.

## Key Files

- [dist_func_cos.cppm](dist_func_cos_cppm_docs.md)
- [dist_func_ip.cppm](dist_func_ip_cppm_docs.md)
- [dist_func_l2.cppm](dist_func_l2_cppm_docs.md)
- [dist_func_lsg_wrapper.cppm](dist_func_lsg_wrapper_cppm_docs.md)
- [dist_func_sparse_ip.cppm](dist_func_sparse_ip_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in knn_hnsw

- `dist_func_cos.cppm` - See full documentation
- `dist_func_ip.cppm` - See full documentation
- `dist_func_l2.cppm` - See full documentation
- `dist_func_lsg_wrapper.cppm` - See full documentation
- `dist_func_sparse_ip.cppm` - See full documentation
- `hnsw_alg.cppm` - See full documentation
- `hnsw_common.cppm` - See full documentation
- `hnsw_handler.cppm` - See full documentation
- `hnsw_handler_impl.cpp` - See full documentation
- `hnsw_lsg_builder.cppm` - See full documentation

*...and 1 more files*

---


# data_store {#src-storage-knn_index-knn_hnsw-data_store}

# Documentation: data_store

## Overview

This folder contains 8 file(s).

**Path:** `src/storage/knn_index/knn_hnsw/data_store`

## Purpose

General purpose directory in the repository.

## Key Files

- [data_store.cppm](data_store_cppm_docs.md)
- [data_store_util.cppm](data_store_util_cppm_docs.md)
- [graph_store.cppm](graph_store_cppm_docs.md)
- [lvq_vec_store.cppm](lvq_vec_store_cppm_docs.md)
- [plain_vec_store.cppm](plain_vec_store_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in data_store

- `data_store.cppm` - See full documentation
- `data_store_util.cppm` - See full documentation
- `graph_store.cppm` - See full documentation
- `lvq_vec_store.cppm` - See full documentation
- `plain_vec_store.cppm` - See full documentation
- `rabitq_vec_store.cppm` - See full documentation
- `sparse_vec_store.cppm` - See full documentation
- `vec_store_type.cppm` - See full documentation

---


# knn_ivf {#src-storage-knn_index-knn_ivf}

# Documentation: knn_ivf

## Overview

This folder contains 13 file(s).

**Path:** `src/storage/knn_index/knn_ivf`

## Purpose

C/C++ source directory.

## Key Files

- [heap_twin_operation.cppm](heap_twin_operation_cppm_docs.md)
- [ivf_index_data.cppm](ivf_index_data_cppm_docs.md)
- [ivf_index_data_impl.cpp](ivf_index_data_impl_cpp_docs.md)
- [ivf_index_data_in_mem.cppm](ivf_index_data_in_mem_cppm_docs.md)
- [ivf_index_data_in_mem_impl.cpp](ivf_index_data_in_mem_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in knn_ivf

- `heap_twin_operation.cppm` - See full documentation
- `ivf_index_data.cppm` - See full documentation
- `ivf_index_data_impl.cpp` - See full documentation
- `ivf_index_data_in_mem.cppm` - See full documentation
- `ivf_index_data_in_mem_impl.cpp` - See full documentation
- `ivf_index_search.cppm` - See full documentation
- `ivf_index_search_impl.cpp` - See full documentation
- `ivf_index_storage.cpp` - See full documentation
- `ivf_index_storage.cppm` - See full documentation
- `ivf_index_storage_parts_impl.cpp` - See full documentation

*...and 3 more files*

---


# multivector {#src-storage-knn_index-multivector}

# Documentation: multivector

## Overview

This folder contains 2 file(s).

**Path:** `src/storage/knn_index/multivector`

## Purpose

General purpose directory in the repository.

## Key Files

- [multivector_result_handler.cppm](multivector_result_handler_cppm_docs.md)
- [multivector_util.cppm](multivector_util_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in multivector

- `multivector_result_handler.cppm` - See full documentation
- `multivector_util.cppm` - See full documentation

---


# sparse {#src-storage-knn_index-sparse}

# Documentation: sparse

## Overview

This folder contains 12 file(s).

**Path:** `src/storage/knn_index/sparse`

## Purpose

C/C++ source directory.

## Key Files

- [bmp_alg.cppm](bmp_alg_cppm_docs.md)
- [bmp_fwd.cppm](bmp_fwd_cppm_docs.md)
- [bmp_handler.cppm](bmp_handler_cppm_docs.md)
- [bmp_handler_impl.cpp](bmp_handler_impl_cpp_docs.md)
- [bmp_ivt.cppm](bmp_ivt_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in sparse

- `bmp_alg.cppm` - See full documentation
- `bmp_fwd.cppm` - See full documentation
- `bmp_handler.cppm` - See full documentation
- `bmp_handler_impl.cpp` - See full documentation
- `bmp_ivt.cppm` - See full documentation
- `bmp_util.cppm` - See full documentation
- `bmp_util_impl.cpp` - See full documentation
- `bp_reordering.cppm` - See full documentation
- `linscan_alg.cppm` - See full documentation
- `sparse_test_util.cppm` - See full documentation

*...and 2 more files*

---


# entry {#src-storage-meta-entry}

# Documentation: entry

## Overview

This folder contains 1 file(s).

**Path:** `src/storage/meta/entry`

## Purpose

General purpose directory in the repository.

## Key Files

- [data_access_state.cppm](data_access_state_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in entry

- `data_access_state.cppm` - See full documentation

---


# iter {#src-storage-meta-iter}

# Documentation: iter

## Overview

This folder contains 1 file(s).

**Path:** `src/storage/meta/iter`

## Purpose

General purpose directory in the repository.

## Key Files

- [block_column_iter.cppm](block_column_iter_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in iter

- `block_column_iter.cppm` - See full documentation

---


# new_txn {#src-storage-new_txn}

# Documentation: new_txn

## Overview

This folder contains 17 file(s).

**Path:** `src/storage/new_txn`

## Purpose

C/C++ source directory.

## Key Files

- [base_txn_store.cppm](base_txn_store_cppm_docs.md)
- [base_txn_store_impl.cpp](base_txn_store_impl_cpp_docs.md)
- [new_txn.cppm](new_txn_cppm_docs.md)
- [new_txn_data_impl.cpp](new_txn_data_impl_cpp_docs.md)
- [new_txn_impl.cpp](new_txn_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in new_txn

- `base_txn_store.cppm` - See full documentation
- `base_txn_store_impl.cpp` - See full documentation
- `new_txn.cppm` - See full documentation
- `new_txn_data_impl.cpp` - See full documentation
- `new_txn_impl.cpp` - See full documentation
- `new_txn_index_impl.cpp` - See full documentation
- `new_txn_manager.cppm` - See full documentation
- `new_txn_manager_impl.cpp` - See full documentation
- `new_txn_store.cppm` - See full documentation
- `new_txn_store_impl.cpp` - See full documentation

*...and 7 more files*

---


# persistence {#src-storage-persistence}

# Documentation: persistence

## Overview

This folder contains 10 file(s).

**Path:** `src/storage/persistence`

## Purpose

C/C++ source directory.

## Key Files

- [obj_stat_accessor.cppm](obj_stat_accessor_cppm_docs.md)
- [obj_stat_accessor.cppm.deprecated](obj_stat_accessor_cppm_deprecated_docs.md)
- [obj_stat_accessor_impl.cpp](obj_stat_accessor_impl_cpp_docs.md)
- [obj_stat_accessor_impl.cpp.deprecated](obj_stat_accessor_impl_cpp_deprecated_docs.md)
- [obj_status.cppm](obj_status_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in persistence

- `obj_stat_accessor.cppm` - See full documentation
- `obj_stat_accessor.cppm.deprecated` - See full documentation
- `obj_stat_accessor_impl.cpp` - See full documentation
- `obj_stat_accessor_impl.cpp.deprecated` - See full documentation
- `obj_status.cppm` - See full documentation
- `obj_status_impl.cpp` - See full documentation
- `persist_result_handler.cppm` - See full documentation
- `persist_result_handler_impl.cpp` - See full documentation
- `persistence_manager.cppm` - See full documentation
- `persistence_manager_impl.cpp` - See full documentation

---


# secondary_index {#src-storage-secondary_index}

# Documentation: secondary_index

## Overview

This folder contains 7 file(s).

**Path:** `src/storage/secondary_index`

## Purpose

C/C++ source directory.

## Key Files

- [common_query_filter.cppm](common_query_filter_cppm_docs.md)
- [common_query_filter_impl.cpp](common_query_filter_impl_cpp_docs.md)
- [secondary_index_data.cppm](secondary_index_data_cppm_docs.md)
- [secondary_index_data_impl.cpp](secondary_index_data_impl_cpp_docs.md)
- [secondary_index_in_mem.cppm](secondary_index_in_mem_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in secondary_index

- `common_query_filter.cppm` - See full documentation
- `common_query_filter_impl.cpp` - See full documentation
- `secondary_index_data.cppm` - See full documentation
- `secondary_index_data_impl.cpp` - See full documentation
- `secondary_index_in_mem.cppm` - See full documentation
- `secondary_index_in_mem_impl.cpp` - See full documentation
- `secondary_index_pgm.cppm` - See full documentation

---


# tracer {#src-storage-tracer}

# Documentation: tracer

## Overview

This folder contains 5 file(s).

**Path:** `src/storage/tracer`

## Purpose

C/C++ source directory.

## Key Files

- [base_memindex.cppm](base_memindex_cppm_docs.md)
- [base_memindex_impl.cpp](base_memindex_impl_cpp_docs.md)
- [mem_usage_change.cppm](mem_usage_change_cppm_docs.md)
- [memindex_tracer.cppm](memindex_tracer_cppm_docs.md)
- [memindex_tracer_impl.cpp](memindex_tracer_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in tracer

- `base_memindex.cppm` - See full documentation
- `base_memindex_impl.cpp` - See full documentation
- `mem_usage_change.cppm` - See full documentation
- `memindex_tracer.cppm` - See full documentation
- `memindex_tracer_impl.cpp` - See full documentation

---


# wal {#src-storage-wal}

# Documentation: wal

## Overview

This folder contains 8 file(s).

**Path:** `src/storage/wal`

## Purpose

C/C++ source directory.

## Key Files

- [bottom_executor.cppm](bottom_executor_cppm_docs.md)
- [bottom_executor_impl.cpp](bottom_executor_impl_cpp_docs.md)
- [log_file.cppm](log_file_cppm_docs.md)
- [log_file_impl.cpp](log_file_impl_cpp_docs.md)
- [wal_entry.cppm](wal_entry_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in wal

- `bottom_executor.cppm` - See full documentation
- `bottom_executor_impl.cpp` - See full documentation
- `log_file.cppm` - See full documentation
- `log_file_impl.cpp` - See full documentation
- `wal_entry.cppm` - See full documentation
- `wal_entry_impl.cpp` - See full documentation
- `wal_manager.cppm` - See full documentation
- `wal_manager_impl.cpp` - See full documentation

---


# unit_test {#src-unit_test}

# Documentation: unit_test

## Overview

This folder contains 5 file(s).

**Path:** `src/unit_test`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [main.cpp](main_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in unit_test

- `base_test.cppm` - See full documentation
- `base_test_impl.cpp` - See full documentation
- `gtest_expand.h` - See full documentation
- `log_helper.cppm` - See full documentation
- `main.cpp` - See full documentation

---


# common {#src-unit_test-common}

# Documentation: common

## Overview

This folder contains 4 file(s).

**Path:** `src/unit_test/common`

## Purpose

C/C++ source directory.

## Key Files

- [crash_handler.cpp](crash_handler_cpp_docs.md)
- [crash_handler.cppm](crash_handler_cppm_docs.md)
- [crash_handler_impl.cpp](crash_handler_impl_cpp_docs.md)
- [test_simd_ut.cpp](test_simd_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in common

- `crash_handler.cpp` - See full documentation
- `crash_handler.cppm` - See full documentation
- `crash_handler_impl.cpp` - See full documentation
- `test_simd_ut.cpp` - See full documentation

---


# analyzer {#src-unit_test-common-analyzer}

# Documentation: analyzer

## Overview

This folder contains 7 file(s).

**Path:** `src/unit_test/common/analyzer`

## Purpose

C/C++ source directory.

## Key Files

- [chinese_analyzer_ut.cpp](chinese_analyzer_ut_cpp_docs.md)
- [ik_analyzer_ut.cpp](ik_analyzer_ut_cpp_docs.md)
- [ngram_analyzer_ut.cpp](ngram_analyzer_ut_cpp_docs.md)
- [rag_analyzer_ut.cpp](rag_analyzer_ut_cpp_docs.md)
- [standard_analyzer_ut.cpp](standard_analyzer_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in analyzer

- `chinese_analyzer_ut.cpp` - See full documentation
- `ik_analyzer_ut.cpp` - See full documentation
- `ngram_analyzer_ut.cpp` - See full documentation
- `rag_analyzer_ut.cpp` - See full documentation
- `standard_analyzer_ut.cpp` - See full documentation
- `user_defined_analyzer_ut_nimpl.cpp` - See full documentation
- `user_defined_term_weight_nimpl.cpp` - See full documentation

---


# utility {#src-unit_test-common-utility}

# Documentation: utility

## Overview

This folder contains 3 file(s).

**Path:** `src/unit_test/common/utility`

## Purpose

C/C++ source directory.

## Key Files

- [exception_ut.cpp](exception_ut_cpp_docs.md)
- [trim_ut.cpp](trim_ut_cpp_docs.md)
- [utility_ut.cpp](utility_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in utility

- `exception_ut.cpp` - See full documentation
- `trim_ut.cpp` - See full documentation
- `utility_ut.cpp` - See full documentation

---


# expression {#src-unit_test-executor-expression}

# Documentation: expression

## Overview

This folder contains 2 file(s).

**Path:** `src/unit_test/executor/expression`

## Purpose

C/C++ source directory.

## Key Files

- [expression_executor_select_ut.cpp](expression_executor_select_ut_cpp_docs.md)
- [new_expression_evaluator_ut.cpp](new_expression_evaluator_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in expression

- `expression_executor_select_ut.cpp` - See full documentation
- `new_expression_evaluator_ut.cpp` - See full documentation

---


# operator {#src-unit_test-executor-operator}

# Documentation: operator

## Overview

This folder contains 1 file(s).

**Path:** `src/unit_test/executor/operator`

## Purpose

C/C++ source directory.

## Key Files

- [physical_sort_ut_nimpl.cpp](physical_sort_ut_nimpl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in operator

- `physical_sort_ut_nimpl.cpp` - See full documentation

---


# pipeline {#src-unit_test-executor-pipeline}

# Documentation: pipeline

## Overview

This folder contains 2 file(s).

**Path:** `src/unit_test/executor/pipeline`

## Purpose

C/C++ source directory.

## Key Files

- [explain_ut.cpp](explain_ut_cpp_docs.md)
- [fragment_ut.cpp](fragment_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in pipeline

- `explain_ut.cpp` - See full documentation
- `fragment_ut.cpp` - See full documentation

---


# aggregate {#src-unit_test-function-aggregate}

# Documentation: aggregate

## Overview

This folder contains 6 file(s).

**Path:** `src/unit_test/function/aggregate`

## Purpose

C/C++ source directory.

## Key Files

- [avg_functions_ut.cpp](avg_functions_ut_cpp_docs.md)
- [count_functions_ut.cpp](count_functions_ut_cpp_docs.md)
- [first_functions_ut_nimpl.cpp](first_functions_ut_nimpl_cpp_docs.md)
- [max_functions_ut_nimpl.cpp](max_functions_ut_nimpl_cpp_docs.md)
- [min_functions_ut.cpp](min_functions_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in aggregate

- `avg_functions_ut.cpp` - See full documentation
- `count_functions_ut.cpp` - See full documentation
- `first_functions_ut_nimpl.cpp` - See full documentation
- `max_functions_ut_nimpl.cpp` - See full documentation
- `min_functions_ut.cpp` - See full documentation
- `sum_functions_ut.cpp` - See full documentation

---


# cast {#src-unit_test-function-cast}

# Documentation: cast

## Overview

This folder contains 6 file(s).

**Path:** `src/unit_test/function/cast`

## Purpose

C/C++ source directory.

## Key Files

- [bitmap_cast_ut_nimpl.cpp](bitmap_cast_ut_nimpl_cpp_docs.md)
- [bool_cast_ut.cpp](bool_cast_ut_cpp_docs.md)
- [cast_table_ut.cpp](cast_table_ut_cpp_docs.md)
- [embedding_cast_ut.cpp](embedding_cast_ut_cpp_docs.md)
- [uuid_cast_ut_nimpl.cpp](uuid_cast_ut_nimpl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in cast

- `bitmap_cast_ut_nimpl.cpp` - See full documentation
- `bool_cast_ut.cpp` - See full documentation
- `cast_table_ut.cpp` - See full documentation
- `embedding_cast_ut.cpp` - See full documentation
- `uuid_cast_ut_nimpl.cpp` - See full documentation
- `varchar_cast_ut.cpp` - See full documentation

---


# datetime {#src-unit_test-function-cast-datetime}

# Documentation: datetime

## Overview

This folder contains 5 file(s).

**Path:** `src/unit_test/function/cast/datetime`

## Purpose

C/C++ source directory.

## Key Files

- [date_cast_ut.cpp](date_cast_ut_cpp_docs.md)
- [datetime_cast_ut.cpp](datetime_cast_ut_cpp_docs.md)
- [interval_cast_ut.cpp](interval_cast_ut_cpp_docs.md)
- [time_cast_ut.cpp](time_cast_ut_cpp_docs.md)
- [timestamp_cast_ut.cpp](timestamp_cast_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in datetime

- `date_cast_ut.cpp` - See full documentation
- `datetime_cast_ut.cpp` - See full documentation
- `interval_cast_ut.cpp` - See full documentation
- `time_cast_ut.cpp` - See full documentation
- `timestamp_cast_ut.cpp` - See full documentation

---


# decimal {#src-unit_test-function-cast-decimal}

# Documentation: decimal

## Overview

This folder contains 1 file(s).

**Path:** `src/unit_test/function/cast/decimal`

## Purpose

C/C++ source directory.

## Key Files

- [decimal_cast_ut.cpp](decimal_cast_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in decimal

- `decimal_cast_ut.cpp` - See full documentation

---


# float {#src-unit_test-function-cast-float}

# Documentation: float

## Overview

This folder contains 2 file(s).

**Path:** `src/unit_test/function/cast/float`

## Purpose

C/C++ source directory.

## Key Files

- [double_cast_ut.cpp](double_cast_ut_cpp_docs.md)
- [float_cast_ut.cpp](float_cast_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in float

- `double_cast_ut.cpp` - See full documentation
- `float_cast_ut.cpp` - See full documentation

---


# geography {#src-unit_test-function-cast-geography}

# Documentation: geography

## Overview

This folder contains 7 file(s).

**Path:** `src/unit_test/function/cast/geography`

## Purpose

C/C++ source directory.

## Key Files

- [box_cast_ut.cpp](box_cast_ut_cpp_docs.md)
- [circle_cast_ut.cpp](circle_cast_ut_cpp_docs.md)
- [line_cast_ut.cpp](line_cast_ut_cpp_docs.md)
- [line_segment_cast_ut.cpp](line_segment_cast_ut_cpp_docs.md)
- [path_cast_ut_nimpl.cpp](path_cast_ut_nimpl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in geography

- `box_cast_ut.cpp` - See full documentation
- `circle_cast_ut.cpp` - See full documentation
- `line_cast_ut.cpp` - See full documentation
- `line_segment_cast_ut.cpp` - See full documentation
- `path_cast_ut_nimpl.cpp` - See full documentation
- `point_cast_ut.cpp` - See full documentation
- `polygon_cast_ut_nimpl.cpp` - See full documentation

---


# integer_cast {#src-unit_test-function-cast-integer_cast}

# Documentation: integer_cast

## Overview

This folder contains 5 file(s).

**Path:** `src/unit_test/function/cast/integer_cast`

## Purpose

C/C++ source directory.

## Key Files

- [bigint_cast_ut.cpp](bigint_cast_ut_cpp_docs.md)
- [hugeint_cast_ut.cpp](hugeint_cast_ut_cpp_docs.md)
- [integer_cast_ut.cpp](integer_cast_ut_cpp_docs.md)
- [small_integer_cast_ut.cpp](small_integer_cast_ut_cpp_docs.md)
- [tiny_integer_cast_ut.cpp](tiny_integer_cast_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in integer_cast

- `bigint_cast_ut.cpp` - See full documentation
- `hugeint_cast_ut.cpp` - See full documentation
- `integer_cast_ut.cpp` - See full documentation
- `small_integer_cast_ut.cpp` - See full documentation
- `tiny_integer_cast_ut.cpp` - See full documentation

---


# scalar {#src-unit_test-function-scalar}

# Documentation: scalar

## Overview

This folder contains 42 file(s).

**Path:** `src/unit_test/function/scalar`

## Purpose

C/C++ source directory.

## Key Files

- [abs_functions_ut.cpp](abs_functions_ut_cpp_docs.md)
- [add_functions_ut.cpp](add_functions_ut_cpp_docs.md)
- [and_functions_ut.cpp](and_functions_ut_cpp_docs.md)
- [century_functions_ut.cpp](century_functions_ut_cpp_docs.md)
- [current_date_functions_ut.cpp](current_date_functions_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in scalar

- `abs_functions_ut.cpp` - See full documentation
- `add_functions_ut.cpp` - See full documentation
- `and_functions_ut.cpp` - See full documentation
- `century_functions_ut.cpp` - See full documentation
- `current_date_functions_ut.cpp` - See full documentation
- `current_time_functions_ut.cpp` - See full documentation
- `current_timestamp_functions_ut.cpp` - See full documentation
- `date_part_functions_ut.cpp` - See full documentation
- `day_functions_ut.cpp` - See full documentation
- `day_of_month_functions_ut.cpp` - See full documentation

*...and 32 more files*

---


# infinity_cloud {#src-unit_test-infinity_cloud}

# Documentation: infinity_cloud

## Overview

This folder contains 1 file(s).

**Path:** `src/unit_test/infinity_cloud`

## Purpose

C/C++ source directory.

## Key Files

- [upload_meta_to_s3_ut.cpp](upload_meta_to_s3_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in infinity_cloud

- `upload_meta_to_s3_ut.cpp` - See full documentation

---


# main {#src-unit_test-main}

# Documentation: main

## Overview

This folder contains 4 file(s).

**Path:** `src/unit_test/main`

## Purpose

C/C++ source directory.

## Key Files

- [config_ut.cpp](config_ut_cpp_docs.md)
- [infinity_ut.cpp](infinity_ut_cpp_docs.md)
- [query_profiler_ut.cpp](query_profiler_ut_cpp_docs.md)
- [table_ut.cpp](table_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in main

- `config_ut.cpp` - See full documentation
- `infinity_ut.cpp` - See full documentation
- `query_profiler_ut.cpp` - See full documentation
- `table_ut.cpp` - See full documentation

---


# stats {#src-unit_test-main-stats}

# Documentation: stats

## Overview

This folder contains 1 file(s).

**Path:** `src/unit_test/main/stats`

## Purpose

C/C++ source directory.

## Key Files

- [global_resource_usage_ut.cpp](global_resource_usage_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in stats

- `global_resource_usage_ut.cpp` - See full documentation

---


# parallel {#src-unit_test-parallel}

# Documentation: parallel

## Overview

This folder contains 1 file(s).

**Path:** `src/unit_test/parallel`

## Purpose

C/C++ source directory.

## Key Files

- [chaos_ut.cpp](chaos_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in parallel

- `chaos_ut.cpp` - See full documentation

---


# parser {#src-unit_test-parser}

# Documentation: parser

## Overview

This folder contains 6 file(s).

**Path:** `src/unit_test/parser`

## Purpose

C/C++ source directory.

## Key Files

- [float_serialize_ut.cpp](float_serialize_ut_cpp_docs.md)
- [search_driver_ut.cpp](search_driver_ut_cpp_docs.md)
- [sql_file_parsing_test_ut.cpp](sql_file_parsing_test_ut_cpp_docs.md)
- [sql_parser_ut.cpp](sql_parser_ut_cpp_docs.md)
- [sql_select_statement_ut.cpp](sql_select_statement_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in parser

- `float_serialize_ut.cpp` - See full documentation
- `search_driver_ut.cpp` - See full documentation
- `sql_file_parsing_test_ut.cpp` - See full documentation
- `sql_parser_ut.cpp` - See full documentation
- `sql_select_statement_ut.cpp` - See full documentation
- `sql_statement_ut.cpp` - See full documentation

---


# type {#src-unit_test-parser-type}

# Documentation: type

## Overview

This folder contains 3 file(s).

**Path:** `src/unit_test/parser/type`

## Purpose

C/C++ source directory.

## Key Files

- [data_type_ut.cpp](data_type_ut_cpp_docs.md)
- [fp16_ut.cpp](fp16_ut_cpp_docs.md)
- [null_value_ut.cpp](null_value_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in type

- `data_type_ut.cpp` - See full documentation
- `fp16_ut.cpp` - See full documentation
- `null_value_ut.cpp` - See full documentation

---


# complex {#src-unit_test-parser-type-complex}

# Documentation: complex

## Overview

This folder contains 4 file(s).

**Path:** `src/unit_test/parser/type/complex`

## Purpose

C/C++ source directory.

## Key Files

- [bitmap_type_ut_nimpl.cpp](bitmap_type_ut_nimpl_cpp_docs.md)
- [blob_type_ut_nimpl.cpp](blob_type_ut_nimpl_cpp_docs.md)
- [uuid_type_ut.cpp](uuid_type_ut_cpp_docs.md)
- [varchar_ut.cpp](varchar_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in complex

- `bitmap_type_ut_nimpl.cpp` - See full documentation
- `blob_type_ut_nimpl.cpp` - See full documentation
- `uuid_type_ut.cpp` - See full documentation
- `varchar_ut.cpp` - See full documentation

---


# datetime {#src-unit_test-parser-type-datetime}

# Documentation: datetime

## Overview

This folder contains 2 file(s).

**Path:** `src/unit_test/parser/type/datetime`

## Purpose

C/C++ source directory.

## Key Files

- [date_type_old_ut.cpp](date_type_old_ut_cpp_docs.md)
- [date_type_ut.cpp](date_type_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in datetime

- `date_type_old_ut.cpp` - See full documentation
- `date_type_ut.cpp` - See full documentation

---


# geo {#src-unit_test-parser-type-geo}

# Documentation: geo

## Overview

This folder contains 4 file(s).

**Path:** `src/unit_test/parser/type/geo`

## Purpose

C/C++ source directory.

## Key Files

- [box_type_ut.cpp](box_type_ut_cpp_docs.md)
- [path_type_ut_nimpl.cpp](path_type_ut_nimpl_cpp_docs.md)
- [point_type_ut.cpp](point_type_ut_cpp_docs.md)
- [polygon_type_ut_nimpl.cpp](polygon_type_ut_nimpl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in geo

- `box_type_ut.cpp` - See full documentation
- `path_type_ut_nimpl.cpp` - See full documentation
- `point_type_ut.cpp` - See full documentation
- `polygon_type_ut_nimpl.cpp` - See full documentation

---


# heterogeneous {#src-unit_test-parser-type-heterogeneous}

# Documentation: heterogeneous

## Overview

This folder contains 2 file(s).

**Path:** `src/unit_test/parser/type/heterogeneous`

## Purpose

C/C++ source directory.

## Key Files

- [base_mixed_type_ut.cpp](base_mixed_type_ut_cpp_docs.md)
- [mixed_type_ut.cpp](mixed_type_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in heterogeneous

- `base_mixed_type_ut.cpp` - See full documentation
- `mixed_type_ut.cpp` - See full documentation

---


# info {#src-unit_test-parser-type-info}

# Documentation: info

## Overview

This folder contains 2 file(s).

**Path:** `src/unit_test/parser/type/info`

## Purpose

C/C++ source directory.

## Key Files

- [decimal_info_ut.cpp](decimal_info_ut_cpp_docs.md)
- [embedding_info_ut.cpp](embedding_info_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in info

- `decimal_info_ut.cpp` - See full documentation
- `embedding_info_ut.cpp` - See full documentation

---


# planner {#src-unit_test-planner}

# Documentation: planner

## Overview

This folder contains 3 file(s).

**Path:** `src/unit_test/planner`

## Purpose

C/C++ source directory.

## Key Files

- [column_binding_ut.cpp](column_binding_ut_cpp_docs.md)
- [logical_plan_tpch_ut.cpp](logical_plan_tpch_ut_cpp_docs.md)
- [logical_planner_ut_nimpl.cpp](logical_planner_ut_nimpl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in planner

- `column_binding_ut.cpp` - See full documentation
- `logical_plan_tpch_ut.cpp` - See full documentation
- `logical_planner_ut_nimpl.cpp` - See full documentation

---


# storage {#src-unit_test-storage}

# Documentation: storage

## Overview

This folder contains 1 file(s).

**Path:** `src/unit_test/storage`

## Purpose

C/C++ source directory.

## Key Files

- [result_cache_manager_ut.cpp](result_cache_manager_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in storage

- `result_cache_manager_ut.cpp` - See full documentation

---


# bg_task {#src-unit_test-storage-bg_task}

# Documentation: bg_task

## Overview

This folder contains 5 file(s).

**Path:** `src/unit_test/storage/bg_task`

## Purpose

C/C++ source directory.

## Key Files

- [background_process_ut.cpp](background_process_ut_cpp_docs.md)
- [cleanup_task_ut.cpp](cleanup_task_ut_cpp_docs.md)
- [compact_segments_task_ut.cpp](compact_segments_task_ut_cpp_docs.md)
- [dump_index_task_2_ut.cpp](dump_index_task_2_ut_cpp_docs.md)
- [dump_index_task_ut.cpp](dump_index_task_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in bg_task

- `background_process_ut.cpp` - See full documentation
- `cleanup_task_ut.cpp` - See full documentation
- `compact_segments_task_ut.cpp` - See full documentation
- `dump_index_task_2_ut.cpp` - See full documentation
- `dump_index_task_ut.cpp` - See full documentation

---


# binary_fuse_filter {#src-unit_test-storage-binary_fuse_filter}

# Documentation: binary_fuse_filter

## Overview

This folder contains 1 file(s).

**Path:** `src/unit_test/storage/binary_fuse_filter`

## Purpose

Executable binaries and scripts.

## Key Files

- [binary_fuse_filter_test_ut.cpp](binary_fuse_filter_test_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in binary_fuse_filter

- `binary_fuse_filter_test_ut.cpp` - See full documentation

---


# buffer {#src-unit_test-storage-buffer}

# Documentation: buffer

## Overview

This folder contains 3 file(s).

**Path:** `src/unit_test/storage/buffer`

## Purpose

C/C++ source directory.

## Key Files

- [buffer_handle_ut.cpp](buffer_handle_ut_cpp_docs.md)
- [buffer_manager_ut.cpp](buffer_manager_ut_cpp_docs.md)
- [buffer_obj_ut.cpp](buffer_obj_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in buffer

- `buffer_handle_ut.cpp` - See full documentation
- `buffer_manager_ut.cpp` - See full documentation
- `buffer_obj_ut.cpp` - See full documentation

---


# column_vector {#src-unit_test-storage-column_vector}

# Documentation: column_vector

## Overview

This folder contains 14 file(s).

**Path:** `src/unit_test/storage/column_vector`

## Purpose

C/C++ source directory.

## Key Files

- [column_vector_bool_ut.cpp](column_vector_bool_ut_cpp_docs.md)
- [column_vector_date_time_ut.cpp](column_vector_date_time_ut_cpp_docs.md)
- [column_vector_decimal_ut_nimpl.cpp](column_vector_decimal_ut_nimpl_cpp_docs.md)
- [column_vector_embedding_ut.cpp](column_vector_embedding_ut_cpp_docs.md)
- [column_vector_float_ut.cpp](column_vector_float_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in column_vector

- `column_vector_bool_ut.cpp` - See full documentation
- `column_vector_date_time_ut.cpp` - See full documentation
- `column_vector_decimal_ut_nimpl.cpp` - See full documentation
- `column_vector_embedding_ut.cpp` - See full documentation
- `column_vector_float_ut.cpp` - See full documentation
- `column_vector_geo_ut.cpp` - See full documentation
- `column_vector_integer_ut.cpp` - See full documentation
- `column_vector_mixed_ut_nimpl.cpp` - See full documentation
- `column_vector_row_ut.cpp` - See full documentation
- `column_vector_ut.cpp` - See full documentation

*...and 4 more files*

---


# common {#src-unit_test-storage-common}

# Documentation: common

## Overview

This folder contains 3 file(s).

**Path:** `src/unit_test/storage/common`

## Purpose

C/C++ source directory.

## Key Files

- [kv_code_ut.cpp](kv_code_ut_cpp_docs.md)
- [loser_tree_ut.cpp](loser_tree_ut_cpp_docs.md)
- [test_rcu_multimap_ut.cpp](test_rcu_multimap_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in common

- `kv_code_ut.cpp` - See full documentation
- `loser_tree_ut.cpp` - See full documentation
- `test_rcu_multimap_ut.cpp` - See full documentation

---


# definition {#src-unit_test-storage-definition}

# Documentation: definition

## Overview

This folder contains 5 file(s).

**Path:** `src/unit_test/storage/definition`

## Purpose

C/C++ source directory.

## Key Files

- [column_def_ut.cpp](column_def_ut_cpp_docs.md)
- [data_block_ut.cpp](data_block_ut_cpp_docs.md)
- [index_base_ut.cpp](index_base_ut_cpp_docs.md)
- [table_def_ut.cpp](table_def_ut_cpp_docs.md)
- [table_ut.cpp](table_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in definition

- `column_def_ut.cpp` - See full documentation
- `data_block_ut.cpp` - See full documentation
- `index_base_ut.cpp` - See full documentation
- `table_def_ut.cpp` - See full documentation
- `table_ut.cpp` - See full documentation

---


# invertedindex {#src-unit_test-storage-invertedindex}

# Documentation: invertedindex

## Overview

This folder contains 4 file(s).

**Path:** `src/unit_test/storage/invertedindex`

## Purpose

C/C++ source directory.

## Key Files

- [column_inverter_ut.cpp](column_inverter_ut_cpp_docs.md)
- [memory_indexer_ut.cpp](memory_indexer_ut_cpp_docs.md)
- [posting_merger_ut.cpp](posting_merger_ut_cpp_docs.md)
- [posting_writer_ut.cpp](posting_writer_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in invertedindex

- `column_inverter_ut.cpp` - See full documentation
- `memory_indexer_ut.cpp` - See full documentation
- `posting_merger_ut.cpp` - See full documentation
- `posting_writer_ut.cpp` - See full documentation

---


# common {#src-unit_test-storage-invertedindex-common}

# Documentation: common

## Overview

This folder contains 2 file(s).

**Path:** `src/unit_test/storage/invertedindex/common`

## Purpose

C/C++ source directory.

## Key Files

- [external_sort_ut.cpp](external_sort_ut_cpp_docs.md)
- [skiplist_ut_nimpl.cpp](skiplist_ut_nimpl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in common

- `external_sort_ut.cpp` - See full documentation
- `skiplist_ut_nimpl.cpp` - See full documentation

---


# format {#src-unit_test-storage-invertedindex-format}

# Documentation: format

## Overview

This folder contains 10 file(s).

**Path:** `src/unit_test/storage/invertedindex/format`

## Purpose

C/C++ source directory.

## Key Files

- [inmem_doc_list_decoder_ut.cpp](inmem_doc_list_decoder_ut_cpp_docs.md)
- [inmem_position_list_decoder_ut.cpp](inmem_position_list_decoder_ut_cpp_docs.md)
- [position_list_decoder_ut.cpp](position_list_decoder_ut_cpp_docs.md)
- [position_list_encoder_ut.cpp](position_list_encoder_ut_cpp_docs.md)
- [posting_buffer_ut.cpp](posting_buffer_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in format

- `inmem_doc_list_decoder_ut.cpp` - See full documentation
- `inmem_position_list_decoder_ut.cpp` - See full documentation
- `position_list_decoder_ut.cpp` - See full documentation
- `position_list_encoder_ut.cpp` - See full documentation
- `posting_buffer_ut.cpp` - See full documentation
- `posting_byte_slice_reader_ut.cpp` - See full documentation
- `posting_byte_slice_ut.cpp` - See full documentation
- `skiplist_reader_ut.cpp` - See full documentation
- `skiplist_writer_ut.cpp` - See full documentation
- `term_meta_ut.cpp` - See full documentation

---


# fst {#src-unit_test-storage-invertedindex-fst}

# Documentation: fst

## Overview

This folder contains 2 file(s).

**Path:** `src/unit_test/storage/invertedindex/fst`

## Purpose

C/C++ source directory.

## Key Files

- [fst_ut.cpp](fst_ut_cpp_docs.md)
- [registry_ut.cpp](registry_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in fst

- `fst_ut.cpp` - See full documentation
- `registry_ut.cpp` - See full documentation

---


# search {#src-unit_test-storage-invertedindex-search}

# Documentation: search

## Overview

This folder contains 4 file(s).

**Path:** `src/unit_test/storage/invertedindex/search`

## Purpose

C/C++ source directory.

## Key Files

- [highlighter_ut.cpp](highlighter_ut_cpp_docs.md)
- [query_builder_ut.cpp](query_builder_ut_cpp_docs.md)
- [query_match_ut.cpp](query_match_ut_cpp_docs.md)
- [query_parser_and_optimizer_ut.cpp](query_parser_and_optimizer_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in search

- `highlighter_ut.cpp` - See full documentation
- `query_builder_ut.cpp` - See full documentation
- `query_match_ut.cpp` - See full documentation
- `query_parser_and_optimizer_ut.cpp` - See full documentation

---


# io {#src-unit_test-storage-io}

# Documentation: io

## Overview

This folder contains 4 file(s).

**Path:** `src/unit_test/storage/io`

## Purpose

C/C++ source directory.

## Key Files

- [byte_slice_write_read_ut.cpp](byte_slice_write_read_ut_cpp_docs.md)
- [file_write_read_ut.cpp](file_write_read_ut_cpp_docs.md)
- [stream_reader_ut.cpp](stream_reader_ut_cpp_docs.md)
- [virtual_store_ut.cpp](virtual_store_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in io

- `byte_slice_write_read_ut.cpp` - See full documentation
- `file_write_read_ut.cpp` - See full documentation
- `stream_reader_ut.cpp` - See full documentation
- `virtual_store_ut.cpp` - See full documentation

---


# emvb_search {#src-unit_test-storage-knnindex-emvb_search}

# Documentation: emvb_search

## Overview

This folder contains 2 file(s).

**Path:** `src/unit_test/storage/knnindex/emvb_search`

## Purpose

C/C++ source directory.

## Key Files

- [test_emvb_ut.cpp](test_emvb_ut_cpp_docs.md)
- [test_simd_ut.cpp](test_simd_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in emvb_search

- `test_emvb_ut.cpp` - See full documentation
- `test_simd_ut.cpp` - See full documentation

---


# knn_diskann {#src-unit_test-storage-knnindex-knn_diskann}

# Documentation: knn_diskann

## Overview

This folder contains 1 file(s).

**Path:** `src/unit_test/storage/knnindex/knn_diskann`

## Purpose

C/C++ source directory.

## Key Files

- [test_build_diskann_ut_nimpl.cpp](test_build_diskann_ut_nimpl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in knn_diskann

- `test_build_diskann_ut_nimpl.cpp` - See full documentation

---


# knn_flat {#src-unit_test-storage-knnindex-knn_flat}

# Documentation: knn_flat

## Overview

This folder contains 10 file(s).

**Path:** `src/unit_test/storage/knnindex/knn_flat`

## Purpose

C/C++ source directory.

## Key Files

- [knn_flat_ip_blas_reservoir_ut.cpp](knn_flat_ip_blas_reservoir_ut_cpp_docs.md)
- [knn_flat_ip_blas_ut.cpp](knn_flat_ip_blas_ut_cpp_docs.md)
- [knn_flat_ip_reservoir_ut.cpp](knn_flat_ip_reservoir_ut_cpp_docs.md)
- [knn_flat_ip_ut.cpp](knn_flat_ip_ut_cpp_docs.md)
- [knn_flat_l2_blas_reservoir_ut.cpp](knn_flat_l2_blas_reservoir_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in knn_flat

- `knn_flat_ip_blas_reservoir_ut.cpp` - See full documentation
- `knn_flat_ip_blas_ut.cpp` - See full documentation
- `knn_flat_ip_reservoir_ut.cpp` - See full documentation
- `knn_flat_ip_ut.cpp` - See full documentation
- `knn_flat_l2_blas_reservoir_ut.cpp` - See full documentation
- `knn_flat_l2_blas_ut.cpp` - See full documentation
- `knn_flat_l2_reservoir_ut.cpp` - See full documentation
- `knn_flat_l2_top1_blas_ut.cpp` - See full documentation
- `knn_flat_l2_top1_ut.cpp` - See full documentation
- `knn_flat_l2_ut.cpp` - See full documentation

---


# knn_hnsw {#src-unit_test-storage-knnindex-knn_hnsw}

# Documentation: knn_hnsw

## Overview

This folder contains 10 file(s).

**Path:** `src/unit_test/storage/knnindex/knn_hnsw`

## Purpose

C/C++ source directory.

## Key Files

- [test_dist_func2_ut.cpp](test_dist_func2_ut_cpp_docs.md)
- [test_dist_func_ut.cpp](test_dist_func_ut_cpp_docs.md)
- [test_hnsw_bitmask_ut.cpp](test_hnsw_bitmask_ut_cpp_docs.md)
- [test_hnsw_handler_ut.cpp](test_hnsw_handler_ut_cpp_docs.md)
- [test_hnsw_sparse_ut.cpp](test_hnsw_sparse_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in knn_hnsw

- `test_dist_func2_ut.cpp` - See full documentation
- `test_dist_func_ut.cpp` - See full documentation
- `test_hnsw_bitmask_ut.cpp` - See full documentation
- `test_hnsw_handler_ut.cpp` - See full documentation
- `test_hnsw_sparse_ut.cpp` - See full documentation
- `test_hnsw_ut.cpp` - See full documentation
- `test_lsg_build_ut.cpp` - See full documentation
- `test_lvq_ut.cpp` - See full documentation
- `test_quantizer_performance_ut.cpp` - See full documentation
- `test_rabitq_ut.cpp` - See full documentation

---


# knn_ivf {#src-unit_test-storage-knnindex-knn_ivf}

# Documentation: knn_ivf

## Overview

This folder contains 1 file(s).

**Path:** `src/unit_test/storage/knnindex/knn_ivf`

## Purpose

C/C++ source directory.

## Key Files

- [index_ivf_def_ut.cpp](index_ivf_def_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in knn_ivf

- `index_ivf_def_ut.cpp` - See full documentation

---


# knn_sparse {#src-unit_test-storage-knnindex-knn_sparse}

# Documentation: knn_sparse

## Overview

This folder contains 5 file(s).

**Path:** `src/unit_test/storage/knnindex/knn_sparse`

## Purpose

C/C++ source directory.

## Key Files

- [test_bmp_fwd_ut.cpp](test_bmp_fwd_ut_cpp_docs.md)
- [test_bmp_index_ut.cpp](test_bmp_index_ut_cpp_docs.md)
- [test_bmp_ivt_ut.cpp](test_bmp_ivt_ut_cpp_docs.md)
- [test_bp_reordering_ut.cpp](test_bp_reordering_ut_cpp_docs.md)
- [test_linscan_ut.cpp](test_linscan_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in knn_sparse

- `test_bmp_fwd_ut.cpp` - See full documentation
- `test_bmp_index_ut.cpp` - See full documentation
- `test_bmp_ivt_ut.cpp` - See full documentation
- `test_bp_reordering_ut.cpp` - See full documentation
- `test_linscan_ut.cpp` - See full documentation

---


# merge_optimize {#src-unit_test-storage-knnindex-merge_optimize}

# Documentation: merge_optimize

## Overview

This folder contains 1 file(s).

**Path:** `src/unit_test/storage/knnindex/merge_optimize`

## Purpose

C/C++ source directory.

## Key Files

- [test_optimize_ut.cpp](test_optimize_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in merge_optimize

- `test_optimize_ut.cpp` - See full documentation

---


# entry {#src-unit_test-storage-meta-entry}

# Documentation: entry

## Overview

This folder contains 1 file(s).

**Path:** `src/unit_test/storage/meta/entry`

## Purpose

C/C++ source directory.

## Key Files

- [block_version_ut.cpp](block_version_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in entry

- `block_version_ut.cpp` - See full documentation

---


# new_catalog {#src-unit_test-storage-new_catalog}

# Documentation: new_catalog

## Overview

This folder contains 36 file(s).

**Path:** `src/unit_test/storage/new_catalog`

## Purpose

C/C++ source directory.

## Key Files

- [alter_ut.cpp](alter_ut_cpp_docs.md)
- [append_ut.cpp](append_ut_cpp_docs.md)
- [checkpoint1_ut.cpp](checkpoint1_ut_cpp_docs.md)
- [checkpoint_add_column_ut.cpp](checkpoint_add_column_ut_cpp_docs.md)
- [checkpoint_internal_ut.cpp](checkpoint_internal_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in new_catalog

- `alter_ut.cpp` - See full documentation
- `append_ut.cpp` - See full documentation
- `checkpoint1_ut.cpp` - See full documentation
- `checkpoint_add_column_ut.cpp` - See full documentation
- `checkpoint_internal_ut.cpp` - See full documentation
- `cleanup_internal_ut.cpp` - See full documentation
- `cleanup_rollback_txn.cpp` - See full documentation
- `cleanup_ut.cpp` - See full documentation
- `column_ut.cpp` - See full documentation
- `compact_internal_ut.cpp` - See full documentation

*...and 26 more files*

---


# new_request {#src-unit_test-storage-new_request}

# Documentation: new_request

## Overview

This folder contains 5 file(s).

**Path:** `src/unit_test/storage/new_request`

## Purpose

C/C++ source directory.

## Key Files

- [conflict_request_ut.cpp](conflict_request_ut_cpp_docs.md)
- [data_request_ut.cpp](data_request_ut_cpp_docs.md)
- [ddl_request_ut.cpp](ddl_request_ut_cpp_docs.md)
- [index_request_ut.cpp](index_request_ut_cpp_docs.md)
- [request_test.cppm](request_test_cppm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in new_request

- `conflict_request_ut.cpp` - See full documentation
- `data_request_ut.cpp` - See full documentation
- `ddl_request_ut.cpp` - See full documentation
- `index_request_ut.cpp` - See full documentation
- `request_test.cppm` - See full documentation

---


# persistence {#src-unit_test-storage-persistence}

# Documentation: persistence

## Overview

This folder contains 2 file(s).

**Path:** `src/unit_test/storage/persistence`

## Purpose

C/C++ source directory.

## Key Files

- [obj_stat_accessor_ut.cpp](obj_stat_accessor_ut_cpp_docs.md)
- [persistence_manager_ut.cpp](persistence_manager_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in persistence

- `obj_stat_accessor_ut.cpp` - See full documentation
- `persistence_manager_ut.cpp` - See full documentation

---


# secondary_index {#src-unit_test-storage-secondary_index}

# Documentation: secondary_index

## Overview

This folder contains 2 file(s).

**Path:** `src/unit_test/storage/secondary_index`

## Purpose

C/C++ source directory.

## Key Files

- [test_low_cardinality_ut.cpp](test_low_cardinality_ut_cpp_docs.md)
- [test_pgm_ut.cpp](test_pgm_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in secondary_index

- `test_low_cardinality_ut.cpp` - See full documentation
- `test_pgm_ut.cpp` - See full documentation

---


# tracer {#src-unit_test-storage-tracer}

# Documentation: tracer

## Overview

This folder contains 1 file(s).

**Path:** `src/unit_test/storage/tracer`

## Purpose

C/C++ source directory.

## Key Files

- [test_tracer_ut.cpp](test_tracer_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in tracer

- `test_tracer_ut.cpp` - See full documentation

---


# txn {#src-unit_test-storage-txn}

# Documentation: txn

## Overview

This folder contains 4 file(s).

**Path:** `src/unit_test/storage/txn`

## Purpose

C/C++ source directory.

## Key Files

- [conflict_check_ut.cpp](conflict_check_ut_cpp_docs.md)
- [constants_ut.cpp](constants_ut_cpp_docs.md)
- [table_snapshot_test.cpp](table_snapshot_test_cpp_docs.md)
- [table_snapshot_ut.cpp](table_snapshot_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in txn

- `conflict_check_ut.cpp` - See full documentation
- `constants_ut.cpp` - See full documentation
- `table_snapshot_test.cpp` - See full documentation
- `table_snapshot_ut.cpp` - See full documentation

---


# wal {#src-unit_test-storage-wal}

# Documentation: wal

## Overview

This folder contains 4 file(s).

**Path:** `src/unit_test/storage/wal`

## Purpose

C/C++ source directory.

## Key Files

- [recycle_log_ut.cpp](recycle_log_ut_cpp_docs.md)
- [repeat_replay_ut.cpp](repeat_replay_ut_cpp_docs.md)
- [wal_entry_ut.cpp](wal_entry_ut_cpp_docs.md)
- [wal_replay_ut.cpp](wal_replay_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in wal

- `recycle_log_ut.cpp` - See full documentation
- `repeat_replay_ut.cpp` - See full documentation
- `wal_entry_ut.cpp` - See full documentation
- `wal_replay_ut.cpp` - See full documentation

---


# test_helper {#src-unit_test-test_helper}

# Documentation: test_helper

## Overview

This folder contains 2 file(s).

**Path:** `src/unit_test/test_helper`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [sql_runner.cppm](sql_runner_cppm_docs.md)
- [sql_runner_impl.cpp](sql_runner_impl_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test_helper

- `sql_runner.cppm` - See full documentation
- `sql_runner_impl.cpp` - See full documentation

---


# third_party {#src-unit_test-third_party}

# Documentation: third_party

## Overview

This folder contains 2 file(s).

**Path:** `src/unit_test/third_party`

## Purpose

C/C++ source directory.

## Key Files

- [json_ut.cpp](json_ut_cpp_docs.md)
- [test_croaring_ut.cpp](test_croaring_ut_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in third_party

- `json_ut.cpp` - See full documentation
- `test_croaring_ut.cpp` - See full documentation

---


# config {#test-data-config}

# Documentation: config

## Overview

This folder contains 40 file(s).

**Path:** `test/data/config`

## Purpose

Configuration files for the project.

## Key Files

- [infinity_conf.toml](infinity_conf_toml_docs.md)
- [test.toml](test_toml_docs.md)
- [test_buffer_obj.toml](test_buffer_obj_toml_docs.md)
- [test_buffer_obj_2.toml](test_buffer_obj_2_toml_docs.md)
- [test_catalog_delta.toml](test_catalog_delta_toml_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in config

- `infinity_conf.toml` - See full documentation
- `test.toml` - See full documentation
- `test_buffer_obj.toml` - See full documentation
- `test_buffer_obj_2.toml` - See full documentation
- `test_catalog_delta.toml` - See full documentation
- `test_cleanup_task_silent_vfs_off.toml` - See full documentation
- `test_close_bgtask.toml` - See full documentation
- `test_close_bgtask_silent.toml` - See full documentation
- `test_close_bgtask_silent_vfs_off.toml` - See full documentation
- `test_close_bgtask_vfs_off.toml` - See full documentation

*...and 30 more files*

---


# test_alter {#test-data-config-restart_test-test_alter}

# Documentation: test_alter

## Overview

This folder contains 3 file(s).

**Path:** `test/data/config/restart_test/test_alter`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [1.toml](1_toml_docs.md)
- [2.toml](2_toml_docs.md)
- [3.toml](3_toml_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test_alter

- `1.toml` - See full documentation
- `2.toml` - See full documentation
- `3.toml` - See full documentation

---


# test_cleanup {#test-data-config-restart_test-test_cleanup}

# Documentation: test_cleanup

## Overview

This folder contains 2 file(s).

**Path:** `test/data/config/restart_test/test_cleanup`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [1.toml](1_toml_docs.md)
- [2.toml](2_toml_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test_cleanup

- `1.toml` - See full documentation
- `2.toml` - See full documentation

---


# test_compact {#test-data-config-restart_test-test_compact}

# Documentation: test_compact

## Overview

This folder contains 2 file(s).

**Path:** `test/data/config/restart_test/test_compact`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [1.toml](1_toml_docs.md)
- [2.toml](2_toml_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test_compact

- `1.toml` - See full documentation
- `2.toml` - See full documentation

---


# test_drop {#test-data-config-restart_test-test_drop}

# Documentation: test_drop

## Overview

This folder contains 1 file(s).

**Path:** `test/data/config/restart_test/test_drop`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [1.toml](1_toml_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test_drop

- `1.toml` - See full documentation

---


# test_fulltext {#test-data-config-restart_test-test_fulltext}

# Documentation: test_fulltext

## Overview

This folder contains 3 file(s).

**Path:** `test/data/config/restart_test/test_fulltext`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [1.toml](1_toml_docs.md)
- [2.toml](2_toml_docs.md)
- [3.toml](3_toml_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test_fulltext

- `1.toml` - See full documentation
- `2.toml` - See full documentation
- `3.toml` - See full documentation

---


# test_insert {#test-data-config-restart_test-test_insert}

# Documentation: test_insert

## Overview

This folder contains 6 file(s).

**Path:** `test/data/config/restart_test/test_insert`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [1.toml](1_toml_docs.md)
- [2.toml](2_toml_docs.md)
- [3.toml](3_toml_docs.md)
- [4.toml](4_toml_docs.md)
- [5.toml](5_toml_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test_insert

- `1.toml` - See full documentation
- `2.toml` - See full documentation
- `3.toml` - See full documentation
- `4.toml` - See full documentation
- `5.toml` - See full documentation
- `6.toml` - See full documentation

---


# test_memidx {#test-data-config-restart_test-test_memidx}

# Documentation: test_memidx

## Overview

This folder contains 7 file(s).

**Path:** `test/data/config/restart_test/test_memidx`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [1.toml](1_toml_docs.md)
- [2.toml](2_toml_docs.md)
- [3.toml](3_toml_docs.md)
- [4.toml](4_toml_docs.md)
- [5.toml](5_toml_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test_memidx

- `1.toml` - See full documentation
- `2.toml` - See full documentation
- `3.toml` - See full documentation
- `4.toml` - See full documentation
- `5.toml` - See full documentation
- `6.toml` - See full documentation
- `7.toml` - See full documentation

---


# test_snapshot {#test-data-config-restart_test-test_snapshot}

# Documentation: test_snapshot

## Overview

This folder contains 3 file(s).

**Path:** `test/data/config/restart_test/test_snapshot`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [1.toml](1_toml_docs.md)
- [2.toml](2_toml_docs.md)
- [3.toml](3_toml_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test_snapshot

- `1.toml` - See full documentation
- `2.toml` - See full documentation
- `3.toml` - See full documentation

---


# csv {#test-data-csv}

# Documentation: csv

## Overview

This folder contains 35 file(s).

**Path:** `test/data/csv`

## Purpose

General purpose directory in the repository.

## Key Files

- [basic.csv](basic_csv_docs.md)
- [embedding_2.csv](embedding_2_csv_docs.md)
- [embedding_3.csv](embedding_3_csv_docs.md)
- [embedding_float_dim4.csv](embedding_float_dim4_csv_docs.md)
- [embedding_int_dim3.csv](embedding_int_dim3_csv_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in csv

- `basic.csv` - See full documentation
- `embedding_2.csv` - See full documentation
- `embedding_3.csv` - See full documentation
- `embedding_float_dim4.csv` - See full documentation
- `embedding_int_dim3.csv` - See full documentation
- `enwiki_9.csv` - See full documentation
- `enwiki_99.csv` - See full documentation
- `enwiki_9999.csv` - See full documentation
- `enwiki_embedding_9999.csv` - See full documentation
- `fulltext_delete.csv` - See full documentation

*...and 25 more files*

---


# test_sparse {#test-data-csv-test_sparse}

# Documentation: test_sparse

## Overview

This folder contains 12 file(s).

**Path:** `test/data/csv/test_sparse`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [invalid_sparse_bit.csv](invalid_sparse_bit_csv_docs.md)
- [invalid_sparse_bit2.csv](invalid_sparse_bit2_csv_docs.md)
- [invalid_sparse_float.csv](invalid_sparse_float_csv_docs.md)
- [invalid_sparse_float2.csv](invalid_sparse_float2_csv_docs.md)
- [sparse_bit.csv](sparse_bit_csv_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test_sparse

- `invalid_sparse_bit.csv` - See full documentation
- `invalid_sparse_bit2.csv` - See full documentation
- `invalid_sparse_float.csv` - See full documentation
- `invalid_sparse_float2.csv` - See full documentation
- `sparse_bit.csv` - See full documentation
- `sparse_default.csv` - See full documentation
- `sparse_float.csv` - See full documentation
- `sparse_float_unsort.csv` - See full documentation
- `sparse_integer.csv` - See full documentation
- `sparse_knn.csv` - See full documentation

*...and 2 more files*

---


# fvecs {#test-data-fvecs}

# Documentation: fvecs

## Overview

This folder contains 1 file(s).

**Path:** `test/data/fvecs`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_empty.fvecs](test_empty_fvecs_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in fvecs

- `test_empty.fvecs` - See full documentation

---


# hyrise {#test-data-hyrise}

# Documentation: hyrise

## Overview

This folder contains 2 file(s).

**Path:** `test/data/hyrise`

## Purpose

General purpose directory in the repository.

## Key Files

- [bad.sql](bad_sql_docs.md)
- [good.sql](good_sql_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in hyrise

- `bad.sql` - See full documentation
- `good.sql` - See full documentation

---


# infinity {#test-data-infinity}

# Documentation: infinity

## Overview

This folder contains 1 file(s).

**Path:** `test/data/infinity`

## Purpose

General purpose directory in the repository.

## Key Files

- [good.sql](good_sql_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in infinity

- `good.sql` - See full documentation

---


# json {#test-data-json}

# Documentation: json

## Overview

This folder contains 6 file(s).

**Path:** `test/data/json`

## Purpose

General purpose directory in the repository.

## Key Files

- [http_test.json](http_test_json_docs.md)
- [pysdk_multi_test.json](pysdk_multi_test_json_docs.md)
- [pysdk_test.json](pysdk_test_json_docs.md)
- [pysdk_test_default.json](pysdk_test_default_json_docs.md)
- [test_empty.json](test_empty_json_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in json

- `http_test.json` - See full documentation
- `pysdk_multi_test.json` - See full documentation
- `pysdk_test.json` - See full documentation
- `pysdk_test_default.json` - See full documentation
- `test_empty.json` - See full documentation
- `twitter.json` - See full documentation

---


# meta {#test-data-json-meta}

# Documentation: meta

## Overview

This folder contains 10 file(s).

**Path:** `test/data/json/meta`

## Purpose

General purpose directory in the repository.

## Key Files

- [big_data_meta.json](big_data_meta_json_docs.md)
- [db_meta_00.json](db_meta_00_json_docs.md)
- [db_meta_01.json](db_meta_01_json_docs.md)
- [db_meta_02.json](db_meta_02_json_docs.md)
- [hybrid_column_type_meta.json](hybrid_column_type_meta_json_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in meta

- `big_data_meta.json` - See full documentation
- `db_meta_00.json` - See full documentation
- `db_meta_01.json` - See full documentation
- `db_meta_02.json` - See full documentation
- `hybrid_column_type_meta.json` - See full documentation
- `segment_00.json` - See full documentation
- `table_index_00.json` - See full documentation
- `table_index_01.json` - See full documentation
- `table_meta_00.json` - See full documentation
- `table_meta_01.json` - See full documentation

---


# jsonl {#test-data-jsonl}

# Documentation: jsonl

## Overview

This folder contains 7 file(s).

**Path:** `test/data/jsonl`

## Purpose

General purpose directory in the repository.

## Key Files

- [pysdk_test.jsonl](pysdk_test_jsonl_docs.md)
- [test_default.jsonl](test_default_jsonl_docs.md)
- [test_empty.jsonl](test_empty_jsonl_docs.md)
- [test_jsonl.jsonl](test_jsonl_jsonl_docs.md)
- [test_table.jsonl](test_table_jsonl_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in jsonl

- `pysdk_test.jsonl` - See full documentation
- `test_default.jsonl` - See full documentation
- `test_empty.jsonl` - See full documentation
- `test_jsonl.jsonl` - See full documentation
- `test_table.jsonl` - See full documentation
- `test_table_2000.jsonl` - See full documentation
- `test_tensor.jsonl` - See full documentation

---


# test_sparse {#test-data-jsonl-test_sparse}

# Documentation: test_sparse

## Overview

This folder contains 8 file(s).

**Path:** `test/data/jsonl/test_sparse`

## Purpose

Test suite directory with unit and integration tests.

## Key Files

- [invalid_sparse_bit.jsonl](invalid_sparse_bit_jsonl_docs.md)
- [invalid_sparse_bit2.jsonl](invalid_sparse_bit2_jsonl_docs.md)
- [invalid_sparse_float.jsonl](invalid_sparse_float_jsonl_docs.md)
- [sparse_bit.jsonl](sparse_bit_jsonl_docs.md)
- [sparse_default.jsonl](sparse_default_jsonl_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in test_sparse

- `invalid_sparse_bit.jsonl` - See full documentation
- `invalid_sparse_bit2.jsonl` - See full documentation
- `invalid_sparse_float.jsonl` - See full documentation
- `sparse_bit.jsonl` - See full documentation
- `sparse_default.jsonl` - See full documentation
- `sparse_float.jsonl` - See full documentation
- `sparse_float_unsort.jsonl` - See full documentation
- `sparse_integer.jsonl` - See full documentation

---


# scripts {#test-data-scripts}

# Documentation: scripts

## Overview

This folder contains 5 file(s).

**Path:** `test/data/scripts`

## Purpose

Utility scripts for building, testing, and automation.

## Key Files

- [uda1.py](uda1_py_docs.md)
- [uda3.py](uda3_py_docs.md)
- [uda4.py](uda4_py_docs.md)
- [uda5.py](uda5_py_docs.md)
- [uda6.py](uda6_py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in scripts

- `uda1.py` - See full documentation
- `uda3.py` - See full documentation
- `uda4.py` - See full documentation
- `uda5.py` - See full documentation
- `uda6.py` - See full documentation

---


# tpch {#test-data-tpch}

# Documentation: tpch

## Overview

This folder contains 33 file(s).

**Path:** `test/data/tpch`

## Purpose

General purpose directory in the repository.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in tpch

- `README.md` - See full documentation
- `create.sql` - See full documentation
- `drop.sql` - See full documentation
- `insert_customer.sql` - See full documentation
- `insert_lineitem.sql` - See full documentation
- `insert_nation.sql` - See full documentation
- `insert_orders.sql` - See full documentation
- `insert_parts.sql` - See full documentation
- `insert_partsupp.sql` - See full documentation
- `insert_region.sql` - See full documentation

*...and 23 more files*

---


# txt {#test-data-txt}

# Documentation: txt

## Overview

This folder contains 3 file(s).

**Path:** `test/data/txt`

## Purpose

General purpose directory in the repository.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in txt

- `README.md` - See full documentation
- `http_test.txt` - See full documentation
- `pysdk_test.txt` - See full documentation

---


# sql {#test-sql}

# Documentation: sql

## Overview

This folder contains 2 file(s).

**Path:** `test/sql`

## Purpose

General purpose directory in the repository.

## Key Files

- [basic.slt](basic_slt_docs.md)
- [show_comment.slt](show_comment_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in sql

- `basic.slt` - See full documentation
- `show_comment.slt` - See full documentation

---


# config {#test-sql-config}

# Documentation: config

## Overview

This folder contains 1 file(s).

**Path:** `test/sql/config`

## Purpose

Configuration files for the project.

## Key Files

- [cache_config.slt](cache_config_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in config

- `cache_config.slt` - See full documentation

---


# ddl {#test-sql-ddl}

# Documentation: ddl

## Overview

This folder contains 1 file(s).

**Path:** `test/sql/ddl`

## Purpose

General purpose directory in the repository.

## Key Files

- [ddl.slt](ddl_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in ddl

- `ddl.slt` - See full documentation

---


# alter {#test-sql-ddl-alter}

# Documentation: alter

## Overview

This folder contains 4 file(s).

**Path:** `test/sql/ddl/alter`

## Purpose

General purpose directory in the repository.

## Key Files

- [add_columns.slt](add_columns_slt_docs.md)
- [drop_column_with_index.slt](drop_column_with_index_slt_docs.md)
- [drop_columns.slt](drop_columns_slt_docs.md)
- [rename.slt](rename_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in alter

- `add_columns.slt` - See full documentation
- `drop_column_with_index.slt` - See full documentation
- `drop_columns.slt` - See full documentation
- `rename.slt` - See full documentation

---


# drop {#test-sql-ddl-drop}

# Documentation: drop

## Overview

This folder contains 1 file(s).

**Path:** `test/sql/ddl/drop`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_drop.slt](test_drop_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in drop

- `test_drop.slt` - See full documentation

---


# index {#test-sql-ddl-index}

# Documentation: index

## Overview

This folder contains 5 file(s).

**Path:** `test/sql/ddl/index`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_bmp.slt](test_bmp_slt_docs.md)
- [test_hnsw.slt](test_hnsw_slt_docs.md)
- [test_index_comment.slt](test_index_comment_slt_docs.md)
- [test_ivf.slt](test_ivf_slt_docs.md)
- [test_secondary_index.slt](test_secondary_index_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in index

- `test_bmp.slt` - See full documentation
- `test_hnsw.slt` - See full documentation
- `test_index_comment.slt` - See full documentation
- `test_ivf.slt` - See full documentation
- `test_secondary_index.slt` - See full documentation

---


# schema {#test-sql-ddl-schema}

# Documentation: schema

## Overview

This folder contains 1 file(s).

**Path:** `test/sql/ddl/schema`

## Purpose

General purpose directory in the repository.

## Key Files

- [use_schema.slt](use_schema_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in schema

- `use_schema.slt` - See full documentation

---


# type {#test-sql-ddl-type}

# Documentation: type

## Overview

This folder contains 3 file(s).

**Path:** `test/sql/ddl/type`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_array.slt](test_array_slt_docs.md)
- [test_sparse.slt](test_sparse_slt_docs.md)
- [test_sparse_default.slt](test_sparse_default_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in type

- `test_array.slt` - See full documentation
- `test_sparse.slt` - See full documentation
- `test_sparse_default.slt` - See full documentation

---


# dml {#test-sql-dml}

# Documentation: dml

## Overview

This folder contains 1 file(s).

**Path:** `test/sql/dml`

## Purpose

General purpose directory in the repository.

## Key Files

- [update.slt](update_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in dml

- `update.slt` - See full documentation

---


# cleanup {#test-sql-dml-cleanup}

# Documentation: cleanup

## Overview

This folder contains 1 file(s).

**Path:** `test/sql/dml/cleanup`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_cleanup.slt](test_cleanup_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in cleanup

- `test_cleanup.slt` - See full documentation

---


# compact {#test-sql-dml-compact}

# Documentation: compact

## Overview

This folder contains 5 file(s).

**Path:** `test/sql/dml/compact`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_compact.slt](test_compact_slt_docs.md)
- [test_compact_import_insert.slt](test_compact_import_insert_slt_docs.md)
- [test_compact_many_index.slt](test_compact_many_index_slt_docs.md)
- [test_compact_with_delete.slt](test_compact_with_delete_slt_docs.md)
- [test_compact_with_index.slt](test_compact_with_index_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in compact

- `test_compact.slt` - See full documentation
- `test_compact_import_insert.slt` - See full documentation
- `test_compact_many_index.slt` - See full documentation
- `test_compact_with_delete.slt` - See full documentation
- `test_compact_with_index.slt` - See full documentation

---


# delete {#test-sql-dml-delete}

# Documentation: delete

## Overview

This folder contains 3 file(s).

**Path:** `test/sql/dml/delete`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_delete.slt](test_delete_slt_docs.md)
- [test_delete_with_hnsw.slt](test_delete_with_hnsw_slt_docs.md)
- [test_delete_with_ivf.slt](test_delete_with_ivf_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in delete

- `test_delete.slt` - See full documentation
- `test_delete_with_hnsw.slt` - See full documentation
- `test_delete_with_ivf.slt` - See full documentation

---


# export {#test-sql-dml-export}

# Documentation: export

## Overview

This folder contains 4 file(s).

**Path:** `test/sql/dml/export`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_export_default.slt](test_export_default_slt_docs.md)
- [test_export_deleted.slt](test_export_deleted_slt_docs.md)
- [test_export_embedding.slt](test_export_embedding_slt_docs.md)
- [test_export_sparse.slt](test_export_sparse_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in export

- `test_export_default.slt` - See full documentation
- `test_export_deleted.slt` - See full documentation
- `test_export_embedding.slt` - See full documentation
- `test_export_sparse.slt` - See full documentation

---


# import {#test-sql-dml-import}

# Documentation: import

## Overview

This folder contains 12 file(s).

**Path:** `test/sql/dml/import`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_embedding.slt](test_embedding_slt_docs.md)
- [test_import_default.slt](test_import_default_slt_docs.md)
- [test_import_multivector.slt](test_import_multivector_slt_docs.md)
- [test_import_sparse_csv.slt](test_import_sparse_csv_slt_docs.md)
- [test_import_sparse_jsonl.slt](test_import_sparse_jsonl_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in import

- `test_embedding.slt` - See full documentation
- `test_import_default.slt` - See full documentation
- `test_import_multivector.slt` - See full documentation
- `test_import_sparse_csv.slt` - See full documentation
- `test_import_sparse_jsonl.slt` - See full documentation
- `test_import_sparse_unsort.slt` - See full documentation
- `test_import_tensor.slt` - See full documentation
- `test_import_tensor_array.slt` - See full documentation
- `test_import_tensor_jsonl.slt` - See full documentation
- `test_import_time.slt` - See full documentation

*...and 2 more files*

---


# insert {#test-sql-dml-insert}

# Documentation: insert

## Overview

This folder contains 8 file(s).

**Path:** `test/sql/dml/insert`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_insert.slt](test_insert_slt_docs.md)
- [test_insert_default.slt](test_insert_default_slt_docs.md)
- [test_insert_embedding.slt](test_insert_embedding_slt_docs.md)
- [test_insert_multivector.slt](test_insert_multivector_slt_docs.md)
- [test_insert_sparse.slt](test_insert_sparse_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in insert

- `test_insert.slt` - See full documentation
- `test_insert_default.slt` - See full documentation
- `test_insert_embedding.slt` - See full documentation
- `test_insert_multivector.slt` - See full documentation
- `test_insert_sparse.slt` - See full documentation
- `test_insert_tensor.slt` - See full documentation
- `test_insert_tensor_2.slt` - See full documentation
- `test_insert_tensor_array.slt` - See full documentation

---


# mem_index {#test-sql-dml-mem_index}

# Documentation: mem_index

## Overview

This folder contains 1 file(s).

**Path:** `test/sql/dml/mem_index`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_dump_index.slt](test_dump_index_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in mem_index

- `test_dump_index.slt` - See full documentation

---


# dql {#test-sql-dql}

# Documentation: dql

## Overview

This folder contains 4 file(s).

**Path:** `test/sql/dql`

## Purpose

General purpose directory in the repository.

## Key Files

- [fusion.slt](fusion_slt_docs.md)
- [limit.slt](limit_slt_docs.md)
- [select.slt](select_slt_docs.md)
- [select_ts.slt](select_ts_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in dql

- `fusion.slt` - See full documentation
- `limit.slt` - See full documentation
- `select.slt` - See full documentation
- `select_ts.slt` - See full documentation

---


# aggregate {#test-sql-dql-aggregate}

# Documentation: aggregate

## Overview

This folder contains 5 file(s).

**Path:** `test/sql/dql/aggregate`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_agg_load_meta.slt](test_agg_load_meta_slt_docs.md)
- [test_groupby_aggtype.slt](test_groupby_aggtype_slt_docs.md)
- [test_groupby_complex.slt](test_groupby_complex_slt_docs.md)
- [test_groupby_datatype.slt](test_groupby_datatype_slt_docs.md)
- [test_simple_agg.slt](test_simple_agg_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in aggregate

- `test_agg_load_meta.slt` - See full documentation
- `test_groupby_aggtype.slt` - See full documentation
- `test_groupby_complex.slt` - See full documentation
- `test_groupby_datatype.slt` - See full documentation
- `test_simple_agg.slt` - See full documentation

---


# filter {#test-sql-dql-filter}

# Documentation: filter

## Overview

This folder contains 2 file(s).

**Path:** `test/sql/dql/filter`

## Purpose

General purpose directory in the repository.

## Key Files

- [filter_fulltext_function.slt](filter_fulltext_function_slt_docs.md)
- [filter_fulltext_function_minimum_should_match.slt](filter_fulltext_function_minimum_should_match_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in filter

- `filter_fulltext_function.slt` - See full documentation
- `filter_fulltext_function_minimum_should_match.slt` - See full documentation

---


# fulltext {#test-sql-dql-fulltext}

# Documentation: fulltext

## Overview

This folder contains 8 file(s).

**Path:** `test/sql/dql/fulltext`

## Purpose

General purpose directory in the repository.

## Key Files

- [fulltext.slt](fulltext_slt_docs.md)
- [fulltext_delete.slt](fulltext_delete_slt_docs.md)
- [fulltext_keyword.slt](fulltext_keyword_slt_docs.md)
- [fulltext_minimum_should_match.slt](fulltext_minimum_should_match_slt_docs.md)
- [fulltext_whitespace.slt](fulltext_whitespace_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in fulltext

- `fulltext.slt` - See full documentation
- `fulltext_delete.slt` - See full documentation
- `fulltext_keyword.slt` - See full documentation
- `fulltext_minimum_should_match.slt` - See full documentation
- `fulltext_whitespace.slt` - See full documentation
- `fulltext_whitespace_sharp.slt` - See full documentation
- `highlight.slt` - See full documentation
- `rank_features.slt` - See full documentation

---


# cast {#test-sql-dql-function-cast}

# Documentation: cast

## Overview

This folder contains 2 file(s).

**Path:** `test/sql/dql/function/cast`

## Purpose

General purpose directory in the repository.

## Key Files

- [embedding_cast.slt](embedding_cast_slt_docs.md)
- [varchar_cast.slt](varchar_cast_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in cast

- `embedding_cast.slt` - See full documentation
- `varchar_cast.slt` - See full documentation

---


# in {#test-sql-dql-function-in}

# Documentation: in

## Overview

This folder contains 1 file(s).

**Path:** `test/sql/dql/function/in`

## Purpose

General purpose directory in the repository.

## Key Files

- [in.slt](in_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in in

- `in.slt` - See full documentation

---


# index_scan {#test-sql-dql-index_scan}

# Documentation: index_scan

## Overview

This folder contains 5 file(s).

**Path:** `test/sql/dql/index_scan`

## Purpose

General purpose directory in the repository.

## Key Files

- [index_scan_date.slt](index_scan_date_slt_docs.md)
- [index_scan_delete.slt](index_scan_delete_slt_docs.md)
- [index_scan_explain.slt](index_scan_explain_slt_docs.md)
- [index_scan_insert.slt](index_scan_insert_slt_docs.md)
- [index_scan_str.slt](index_scan_str_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in index_scan

- `index_scan_date.slt` - See full documentation
- `index_scan_delete.slt` - See full documentation
- `index_scan_explain.slt` - See full documentation
- `index_scan_insert.slt` - See full documentation
- `index_scan_str.slt` - See full documentation

---


# embedding {#test-sql-dql-knn-embedding}

# Documentation: embedding

## Overview

This folder contains 24 file(s).

**Path:** `test/sql/dql/knn/embedding`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_knn_binary_hamming.slt](test_knn_binary_hamming_slt_docs.md)
- [test_knn_cos.slt](test_knn_cos_slt_docs.md)
- [test_knn_given_index_name.slt](test_knn_given_index_name_slt_docs.md)
- [test_knn_hnsw_cos.slt](test_knn_hnsw_cos_slt_docs.md)
- [test_knn_hnsw_cos_lsg.slt](test_knn_hnsw_cos_lsg_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in embedding

- `test_knn_binary_hamming.slt` - See full documentation
- `test_knn_cos.slt` - See full documentation
- `test_knn_given_index_name.slt` - See full documentation
- `test_knn_hnsw_cos.slt` - See full documentation
- `test_knn_hnsw_cos_lsg.slt` - See full documentation
- `test_knn_hnsw_i8.slt` - See full documentation
- `test_knn_hnsw_ip.slt` - See full documentation
- `test_knn_hnsw_ip_filter.slt` - See full documentation
- `test_knn_hnsw_l2.slt` - See full documentation
- `test_knn_hnsw_l2_filter.slt` - See full documentation

*...and 14 more files*

---


# multivector {#test-sql-dql-knn-multivector}

# Documentation: multivector

## Overview

This folder contains 1 file(s).

**Path:** `test/sql/dql/knn/multivector`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_multivector_cos.slt](test_multivector_cos_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in multivector

- `test_multivector_cos.slt` - See full documentation

---


# sparse {#test-sql-dql-knn-sparse}

# Documentation: sparse

## Overview

This folder contains 6 file(s).

**Path:** `test/sql/dql/knn/sparse`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_knn_sparse.slt](test_knn_sparse_slt_docs.md)
- [test_knn_sparse_bit.slt](test_knn_sparse_bit_slt_docs.md)
- [test_knn_sparse_bmp.slt](test_knn_sparse_bmp_slt_docs.md)
- [test_knn_sparse_bmp_filter.slt](test_knn_sparse_bmp_filter_slt_docs.md)
- [test_knn_sparse_bmp_realtime.slt](test_knn_sparse_bmp_realtime_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in sparse

- `test_knn_sparse.slt` - See full documentation
- `test_knn_sparse_bit.slt` - See full documentation
- `test_knn_sparse_bmp.slt` - See full documentation
- `test_knn_sparse_bmp_filter.slt` - See full documentation
- `test_knn_sparse_bmp_realtime.slt` - See full documentation
- `test_knn_sparse_integer.slt` - See full documentation

---


# tensor {#test-sql-dql-knn-tensor}

# Documentation: tensor

## Overview

This folder contains 5 file(s).

**Path:** `test/sql/dql/knn/tensor`

## Purpose

General purpose directory in the repository.

## Key Files

- [fusion_rerank_maxsim.slt](fusion_rerank_maxsim_slt_docs.md)
- [fusion_rerank_tensorarray_maxsim.slt](fusion_rerank_tensorarray_maxsim_slt_docs.md)
- [tensor_array_bit_maxsim.slt](tensor_array_bit_maxsim_slt_docs.md)
- [tensor_array_maxsim.slt](tensor_array_maxsim_slt_docs.md)
- [tensor_maxsim.slt](tensor_maxsim_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in tensor

- `fusion_rerank_maxsim.slt` - See full documentation
- `fusion_rerank_tensorarray_maxsim.slt` - See full documentation
- `tensor_array_bit_maxsim.slt` - See full documentation
- `tensor_array_maxsim.slt` - See full documentation
- `tensor_maxsim.slt` - See full documentation

---


# projection {#test-sql-dql-projection}

# Documentation: projection

## Overview

This folder contains 1 file(s).

**Path:** `test/sql/dql/projection`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_table_star.slt](test_table_star_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in projection

- `test_table_star.slt` - See full documentation

---


# rbo_rule {#test-sql-dql-rbo_rule}

# Documentation: rbo_rule

## Overview

This folder contains 1 file(s).

**Path:** `test/sql/dql/rbo_rule`

## Purpose

General purpose directory in the repository.

## Key Files

- [column_pruner.slt](column_pruner_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in rbo_rule

- `column_pruner.slt` - See full documentation

---


# result_cache {#test-sql-dql-result_cache}

# Documentation: result_cache

## Overview

This folder contains 6 file(s).

**Path:** `test/sql/dql/result_cache`

## Purpose

General purpose directory in the repository.

## Key Files

- [cached_fulltext.slt](cached_fulltext_slt_docs.md)
- [cached_index_scan.slt](cached_index_scan_slt_docs.md)
- [cached_knn_scan.slt](cached_knn_scan_slt_docs.md)
- [cached_limit.slt](cached_limit_slt_docs.md)
- [cached_sparse_scan.slt](cached_sparse_scan_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in result_cache

- `cached_fulltext.slt` - See full documentation
- `cached_index_scan.slt` - See full documentation
- `cached_knn_scan.slt` - See full documentation
- `cached_limit.slt` - See full documentation
- `cached_sparse_scan.slt` - See full documentation
- `cached_tensor_scan.slt` - See full documentation

---


# sort_top {#test-sql-dql-sort_top}

# Documentation: sort_top

## Overview

This folder contains 3 file(s).

**Path:** `test/sql/dql/sort_top`

## Purpose

General purpose directory in the repository.

## Key Files

- [sort_by_fail.slt](sort_by_fail_slt_docs.md)
- [sort_by_function.slt](sort_by_function_slt_docs.md)
- [top.slt](top_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in sort_top

- `sort_by_fail.slt` - See full documentation
- `sort_by_function.slt` - See full documentation
- `top.slt` - See full documentation

---


# type {#test-sql-dql-type}

# Documentation: type

## Overview

This folder contains 7 file(s).

**Path:** `test/sql/dql/type`

## Purpose

General purpose directory in the repository.

## Key Files

- [boolean.slt](boolean_slt_docs.md)
- [date_time_datetime_timestamp.slt](date_time_datetime_timestamp_slt_docs.md)
- [datetime_function.slt](datetime_function_slt_docs.md)
- [fp16_bf16.slt](fp16_bf16_slt_docs.md)
- [math.slt](math_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in type

- `boolean.slt` - See full documentation
- `date_time_datetime_timestamp.slt` - See full documentation
- `datetime_function.slt` - See full documentation
- `fp16_bf16.slt` - See full documentation
- `math.slt` - See full documentation
- `truncate.slt` - See full documentation
- `varchar.slt` - See full documentation

---


# unnest {#test-sql-dql-unnest}

# Documentation: unnest

## Overview

This folder contains 2 file(s).

**Path:** `test/sql/dql/unnest`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_unnest.slt](test_unnest_slt_docs.md)
- [test_unnest_type.slt](test_unnest_type_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in unnest

- `test_unnest.slt` - See full documentation
- `test_unnest_type.slt` - See full documentation

---


# explain {#test-sql-explain}

# Documentation: explain

## Overview

This folder contains 3 file(s).

**Path:** `test/sql/explain`

## Purpose

General purpose directory in the repository.

## Key Files

- [explain.slt](explain_slt_docs.md)
- [explain_fusion.slt](explain_fusion_slt_docs.md)
- [explain_sort.slt](explain_sort_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in explain

- `explain.slt` - See full documentation
- `explain_fusion.slt` - See full documentation
- `explain_sort.slt` - See full documentation

---


# show {#test-sql-show}

# Documentation: show

## Overview

This folder contains 1 file(s).

**Path:** `test/sql/show`

## Purpose

General purpose directory in the repository.

## Key Files

- [show.slt](show_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in show

- `show.slt` - See full documentation

---


# snapshot {#test-sql-snapshot}

# Documentation: snapshot

## Overview

This folder contains 10 file(s).

**Path:** `test/sql/snapshot`

## Purpose

General purpose directory in the repository.

## Key Files

- [test_bmp_restore_empty.slt](test_bmp_restore_empty_slt_docs.md)
- [test_hnsw_restore.slt](test_hnsw_restore_slt_docs.md)
- [test_hnsw_restore_empty.slt](test_hnsw_restore_empty_slt_docs.md)
- [test_index_comment.slt](test_index_comment_slt_docs.md)
- [test_index_comment_restore.slt](test_index_comment_restore_slt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in snapshot

- `test_bmp_restore_empty.slt` - See full documentation
- `test_hnsw_restore.slt` - See full documentation
- `test_hnsw_restore_empty.slt` - See full documentation
- `test_index_comment.slt` - See full documentation
- `test_index_comment_restore.slt` - See full documentation
- `test_index_comment_restore_empty.slt` - See full documentation
- `test_ivf_restore.slt` - See full documentation
- `test_ivf_restore_empty.slt` - See full documentation
- `test_secondary_index_restore.slt` - See full documentation
- `test_secondary_index_restore_empty.slt` - See full documentation

---


# third_party {#third_party}

# Documentation: third_party

## Overview

This folder contains 2 file(s).

**Path:** `third_party`

## Purpose

General purpose directory in the repository.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in third_party

- `CMakeLists.txt` - See full documentation
- `versions` - See full documentation

---


# base64 {#third_party-base64}

# Documentation: base64

## Overview

This folder contains 2 file(s).

**Path:** `third_party/base64`

## Purpose

General purpose directory in the repository.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in base64

- `LICENSE` - See full documentation
- `README.md` - See full documentation

---


# include {#third_party-base64-include}

# Documentation: include

## Overview

This folder contains 1 file(s).

**Path:** `third_party/base64/include`

## Purpose

Header files and public interfaces.

## Key Files

- [base64.hpp](base64_hpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in include

- `base64.hpp` - See full documentation

---


# cppjieba {#third_party-cppjieba}

# Documentation: cppjieba

## Overview

This folder contains 3 file(s).

**Path:** `third_party/cppjieba`

## Purpose

General purpose directory in the repository.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in cppjieba

- `LICENSE` - See full documentation
- `README.md` - See full documentation
- `README_EN.md` - See full documentation

---


# limonp {#third_party-cppjieba-deps-limonp}

# Documentation: limonp

## Overview

This folder contains 2 file(s).

**Path:** `third_party/cppjieba/deps/limonp`

## Purpose

General purpose directory in the repository.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in limonp

- `LICENSE` - See full documentation
- `README.md` - See full documentation

---


# limonp {#third_party-cppjieba-deps-limonp-include-limonp}

# Documentation: limonp

## Overview

This folder contains 4 file(s).

**Path:** `third_party/cppjieba/deps/limonp/include/limonp`

## Purpose

C/C++ source directory.

## Key Files

- [LocalVector.hpp](LocalVector_hpp_docs.md)
- [Logging.hpp](Logging_hpp_docs.md)
- [StdExtension.hpp](StdExtension_hpp_docs.md)
- [StringUtil.hpp](StringUtil_hpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in limonp

- `LocalVector.hpp` - See full documentation
- `Logging.hpp` - See full documentation
- `StdExtension.hpp` - See full documentation
- `StringUtil.hpp` - See full documentation

---


# cppjieba {#third_party-cppjieba-include-cppjieba}

# Documentation: cppjieba

## Overview

This folder contains 16 file(s).

**Path:** `third_party/cppjieba/include/cppjieba`

## Purpose

C/C++ source directory.

## Key Files

- [DictTrie.hpp](DictTrie_hpp_docs.md)
- [FullSegment.hpp](FullSegment_hpp_docs.md)
- [HMMModel.hpp](HMMModel_hpp_docs.md)
- [HMMSegment.hpp](HMMSegment_hpp_docs.md)
- [Jieba.hpp](Jieba_hpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in cppjieba

- `DictTrie.hpp` - See full documentation
- `FullSegment.hpp` - See full documentation
- `HMMModel.hpp` - See full documentation
- `HMMSegment.hpp` - See full documentation
- `Jieba.hpp` - See full documentation
- `KeywordExtractor.hpp` - See full documentation
- `MPSegment.hpp` - See full documentation
- `MixSegment.hpp` - See full documentation
- `PosTagger.hpp` - See full documentation
- `PreFilter.hpp` - See full documentation

*...and 6 more files*

---


# curl {#third_party-curl}

# Documentation: curl

## Overview

This folder contains 4 file(s).

**Path:** `third_party/curl`

## Purpose

General purpose directory in the repository.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in curl

- `CMakeLists.txt` - See full documentation
- `curl-config.in` - See full documentation
- `libcurl.def` - See full documentation
- `libcurl.pc.in` - See full documentation

---


# CMake {#third_party-curl-CMake}

# Documentation: CMake

## Overview

This folder contains 23 file(s).

**Path:** `third_party/curl/CMake`

## Purpose

C/C++ source directory.

## Key Files

- [CMakeConfigurableFile.in](CMakeConfigurableFile_in_docs.md)
- [CurlSymbolHiding.cmake](CurlSymbolHiding_cmake_docs.md)
- [CurlTests.c](CurlTests_c_docs.md)
- [FindBearSSL.cmake](FindBearSSL_cmake_docs.md)
- [FindBrotli.cmake](FindBrotli_cmake_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in CMake

- `CMakeConfigurableFile.in` - See full documentation
- `CurlSymbolHiding.cmake` - See full documentation
- `CurlTests.c` - See full documentation
- `FindBearSSL.cmake` - See full documentation
- `FindBrotli.cmake` - See full documentation
- `FindCARES.cmake` - See full documentation
- `FindGSS.cmake` - See full documentation
- `FindLibPSL.cmake` - See full documentation
- `FindLibSSH2.cmake` - See full documentation
- `FindMSH3.cmake` - See full documentation

*...and 13 more files*

---


# Platforms {#third_party-curl-CMake-Platforms}

# Documentation: Platforms

## Overview

This folder contains 1 file(s).

**Path:** `third_party/curl/CMake/Platforms`

## Purpose

General purpose directory in the repository.

## Key Files

- [WindowsCache.cmake](WindowsCache_cmake_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in Platforms

- `WindowsCache.cmake` - See full documentation

---


# include {#third_party-curl-include}

# Documentation: include

## Overview

This folder contains 3 file(s).

**Path:** `third_party/curl/include`

## Purpose

Header files and public interfaces.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in include

- `Makefile.am` - See full documentation
- `Makefile.in` - See full documentation
- `README.md` - See full documentation

---


# curl {#third_party-curl-include-curl}

# Documentation: curl

## Overview

This folder contains 14 file(s).

**Path:** `third_party/curl/include/curl`

## Purpose

C/C++ source directory.

## Key Files

- [Makefile.am](Makefile_am_docs.md)
- [Makefile.in](Makefile_in_docs.md)
- [curl.h](curl_h_docs.md)
- [curlver.h](curlver_h_docs.md)
- [easy.h](easy_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in curl

- `Makefile.am` - See full documentation
- `Makefile.in` - See full documentation
- `curl.h` - See full documentation
- `curlver.h` - See full documentation
- `easy.h` - See full documentation
- `header.h` - See full documentation
- `mprintf.h` - See full documentation
- `multi.h` - See full documentation
- `options.h` - See full documentation
- `stdcheaders.h` - See full documentation

*...and 4 more files*

---


# lib {#third_party-curl-lib}

# Documentation: lib

## Overview

This folder contains 288 file(s).

**Path:** `third_party/curl/lib`

## Purpose

Library code and dependencies.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with multiple diverse file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in lib

- `.checksrc` - See full documentation
- `CMakeLists.txt` - See full documentation
- `Makefile.am` - See full documentation
- `Makefile.in` - See full documentation
- `Makefile.inc` - See full documentation
- `Makefile.mk` - See full documentation
- `Makefile.soname` - See full documentation
- `altsvc.c` - See full documentation
- `altsvc.h` - See full documentation
- `amigaos.c` - See full documentation

*...and 278 more files*

---


# vauth {#third_party-curl-lib-vauth}

# Documentation: vauth

## Overview

This folder contains 16 file(s).

**Path:** `third_party/curl/lib/vauth`

## Purpose

C/C++ source directory.

## Key Files

- [cleartext.c](cleartext_c_docs.md)
- [cram.c](cram_c_docs.md)
- [digest.c](digest_c_docs.md)
- [digest.h](digest_h_docs.md)
- [digest_sspi.c](digest_sspi_c_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in vauth

- `cleartext.c` - See full documentation
- `cram.c` - See full documentation
- `digest.c` - See full documentation
- `digest.h` - See full documentation
- `digest_sspi.c` - See full documentation
- `gsasl.c` - See full documentation
- `krb5_gssapi.c` - See full documentation
- `krb5_sspi.c` - See full documentation
- `ntlm.c` - See full documentation
- `ntlm.h` - See full documentation

*...and 6 more files*

---


# vquic {#third_party-curl-lib-vquic}

# Documentation: vquic

## Overview

This folder contains 13 file(s).

**Path:** `third_party/curl/lib/vquic`

## Purpose

C/C++ source directory.

## Key Files

- [curl_msh3.c](curl_msh3_c_docs.md)
- [curl_msh3.h](curl_msh3_h_docs.md)
- [curl_ngtcp2.c](curl_ngtcp2_c_docs.md)
- [curl_ngtcp2.h](curl_ngtcp2_h_docs.md)
- [curl_osslq.c](curl_osslq_c_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in vquic

- `curl_msh3.c` - See full documentation
- `curl_msh3.h` - See full documentation
- `curl_ngtcp2.c` - See full documentation
- `curl_ngtcp2.h` - See full documentation
- `curl_osslq.c` - See full documentation
- `curl_osslq.h` - See full documentation
- `curl_quiche.c` - See full documentation
- `curl_quiche.h` - See full documentation
- `vquic-tls.c` - See full documentation
- `vquic-tls.h` - See full documentation

*...and 3 more files*

---


# vssh {#third_party-curl-lib-vssh}

# Documentation: vssh

## Overview

This folder contains 4 file(s).

**Path:** `third_party/curl/lib/vssh`

## Purpose

C/C++ source directory.

## Key Files

- [libssh.c](libssh_c_docs.md)
- [libssh2.c](libssh2_c_docs.md)
- [ssh.h](ssh_h_docs.md)
- [wolfssh.c](wolfssh_c_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in vssh

- `libssh.c` - See full documentation
- `libssh2.c` - See full documentation
- `ssh.h` - See full documentation
- `wolfssh.c` - See full documentation

---


# vtls {#third_party-curl-lib-vtls}

# Documentation: vtls

## Overview

This folder contains 31 file(s).

**Path:** `third_party/curl/lib/vtls`

## Purpose

C/C++ source directory.

## Key Files

- [bearssl.c](bearssl_c_docs.md)
- [bearssl.h](bearssl_h_docs.md)
- [cipher_suite.c](cipher_suite_c_docs.md)
- [cipher_suite.h](cipher_suite_h_docs.md)
- [gtls.c](gtls_c_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in vtls

- `bearssl.c` - See full documentation
- `bearssl.h` - See full documentation
- `cipher_suite.c` - See full documentation
- `cipher_suite.h` - See full documentation
- `gtls.c` - See full documentation
- `gtls.h` - See full documentation
- `hostcheck.c` - See full documentation
- `hostcheck.h` - See full documentation
- `keylog.c` - See full documentation
- `keylog.h` - See full documentation

*...and 21 more files*

---


# src {#third_party-curl-src}

# Documentation: src

## Overview

This folder contains 98 file(s).

**Path:** `third_party/curl/src`

## Purpose

Source code directory containing the main implementation.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with multiple diverse file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in src

- `.checksrc` - See full documentation
- `CMakeLists.txt` - See full documentation
- `Makefile.am` - See full documentation
- `Makefile.in` - See full documentation
- `Makefile.inc` - See full documentation
- `Makefile.mk` - See full documentation
- `curl.rc` - See full documentation
- `mkhelp.pl` - See full documentation
- `slist_wc.c` - See full documentation
- `slist_wc.h` - See full documentation

*...and 88 more files*

---


# curlpp {#third_party-curlpp}

# Documentation: curlpp

## Overview

This folder contains 2 file(s).

**Path:** `third_party/curlpp`

## Purpose

General purpose directory in the repository.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in curlpp

- `CMakeLists.txt` - See full documentation
- `Readme.md` - See full documentation

---


# curlpp {#third_party-curlpp-include-curlpp}

# Documentation: curlpp

## Overview

This folder contains 14 file(s).

**Path:** `third_party/curlpp/include/curlpp`

## Purpose

C/C++ source directory.

## Key Files

- [Easy.hpp](Easy_hpp_docs.md)
- [Easy.inl](Easy_inl_docs.md)
- [Exception.hpp](Exception_hpp_docs.md)
- [Form.hpp](Form_hpp_docs.md)
- [Info.hpp](Info_hpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in curlpp

- `Easy.hpp` - See full documentation
- `Easy.inl` - See full documentation
- `Exception.hpp` - See full documentation
- `Form.hpp` - See full documentation
- `Info.hpp` - See full documentation
- `Info.inl` - See full documentation
- `Infos.hpp` - See full documentation
- `Multi.hpp` - See full documentation
- `Option.hpp` - See full documentation
- `Option.inl` - See full documentation

*...and 4 more files*

---


# internal {#third_party-curlpp-include-curlpp-internal}

# Documentation: internal

## Overview

This folder contains 9 file(s).

**Path:** `third_party/curlpp/include/curlpp/internal`

## Purpose

C/C++ source directory.

## Key Files

- [CurlHandle.hpp](CurlHandle_hpp_docs.md)
- [CurlHandle.inl](CurlHandle_inl_docs.md)
- [OptionContainer.hpp](OptionContainer_hpp_docs.md)
- [OptionContainer.inl](OptionContainer_inl_docs.md)
- [OptionContainerType.hpp](OptionContainerType_hpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in internal

- `CurlHandle.hpp` - See full documentation
- `CurlHandle.inl` - See full documentation
- `OptionContainer.hpp` - See full documentation
- `OptionContainer.inl` - See full documentation
- `OptionContainerType.hpp` - See full documentation
- `OptionList.hpp` - See full documentation
- `OptionSetter.hpp` - See full documentation
- `OptionSetter.inl` - See full documentation
- `SList.hpp` - See full documentation

---


# utilspp {#third_party-curlpp-include-utilspp}

# Documentation: utilspp

## Overview

This folder contains 11 file(s).

**Path:** `third_party/curlpp/include/utilspp`

## Purpose

C/C++ source directory.

## Key Files

- [EmptyType.hpp](EmptyType_hpp_docs.md)
- [NonCopyable.hpp](NonCopyable_hpp_docs.md)
- [NullType.hpp](NullType_hpp_docs.md)
- [SmartPtr.hpp](SmartPtr_hpp_docs.md)
- [ThreadingFactoryMutex.hpp](ThreadingFactoryMutex_hpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in utilspp

- `EmptyType.hpp` - See full documentation
- `NonCopyable.hpp` - See full documentation
- `NullType.hpp` - See full documentation
- `SmartPtr.hpp` - See full documentation
- `ThreadingFactoryMutex.hpp` - See full documentation
- `ThreadingFactoryMutex.inl` - See full documentation
- `ThreadingSingle.hpp` - See full documentation
- `ThreadingSingle.inl` - See full documentation
- `TypeList.hpp` - See full documentation
- `TypeTrait.hpp` - See full documentation

*...and 1 more files*

---


# curlpp {#third_party-curlpp-src-curlpp}

# Documentation: curlpp

## Overview

This folder contains 8 file(s).

**Path:** `third_party/curlpp/src/curlpp`

## Purpose

C/C++ source directory.

## Key Files

- [Easy.cpp](Easy_cpp_docs.md)
- [Exception.cpp](Exception_cpp_docs.md)
- [Form.cpp](Form_cpp_docs.md)
- [Info.cpp](Info_cpp_docs.md)
- [Multi.cpp](Multi_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in curlpp

- `Easy.cpp` - See full documentation
- `Exception.cpp` - See full documentation
- `Form.cpp` - See full documentation
- `Info.cpp` - See full documentation
- `Multi.cpp` - See full documentation
- `OptionBase.cpp` - See full documentation
- `Options.cpp` - See full documentation
- `cURLpp.cpp` - See full documentation

---


# internal {#third_party-curlpp-src-curlpp-internal}

# Documentation: internal

## Overview

This folder contains 4 file(s).

**Path:** `third_party/curlpp/src/curlpp/internal`

## Purpose

C/C++ source directory.

## Key Files

- [CurlHandle.cpp](CurlHandle_cpp_docs.md)
- [OptionList.cpp](OptionList_cpp_docs.md)
- [OptionSetter.cpp](OptionSetter_cpp_docs.md)
- [SList.cpp](SList_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in internal

- `CurlHandle.cpp` - See full documentation
- `OptionList.cpp` - See full documentation
- `OptionSetter.cpp` - See full documentation
- `SList.cpp` - See full documentation

---


# darts {#third_party-darts}

# Documentation: darts

## Overview

This folder contains 1 file(s).

**Path:** `third_party/darts`

## Purpose

C/C++ source directory.

## Key Files

- [darts.h](darts_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in darts

- `darts.h` - See full documentation

---


# eigen-3.4.0 {#third_party-eigen-340}

# Documentation: eigen-3.4.0

## Overview

This folder contains 5 file(s).

**Path:** `third_party/eigen-3.4.0`

## Purpose

C/C++ source directory.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with multiple diverse file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in eigen-3.4.0

- `COPYING.MPL2` - See full documentation
- `COPYING.README` - See full documentation
- `JacobiSVD.h` - See full documentation
- `NOTICE` - See full documentation
- `README.md` - See full documentation

---


# fastpfor {#third_party-fastpfor}

# Documentation: fastpfor

## Overview

This folder contains 2 file(s).

**Path:** `third_party/fastpfor`

## Purpose

General purpose directory in the repository.

## Key Files

- [README.md](README_md_docs.md)
- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in fastpfor

- `CMakeLists.txt` - See full documentation
- `README.md` - See full documentation

---


# cmake_modules {#third_party-fastpfor-cmake_modules}

# Documentation: cmake_modules

## Overview

This folder contains 4 file(s).

**Path:** `third_party/fastpfor/cmake_modules`

## Purpose

General purpose directory in the repository.

## Key Files

- [AppendCompilerFlags.cmake](AppendCompilerFlags_cmake_docs.md)
- [DetectCPUFeatures.cmake](DetectCPUFeatures_cmake_docs.md)
- [environment.cmake](environment_cmake_docs.md)
- [simde.cmake](simde_cmake_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in cmake_modules

- `AppendCompilerFlags.cmake` - See full documentation
- `DetectCPUFeatures.cmake` - See full documentation
- `environment.cmake` - See full documentation
- `simde.cmake` - See full documentation

---


# headers {#third_party-fastpfor-headers}

# Documentation: headers

## Overview

This folder contains 49 file(s).

**Path:** `third_party/fastpfor/headers`

## Purpose

C/C++ source directory.

## Key Files

- [VarIntG8IU.h](VarIntG8IU_h_docs.md)
- [bitpacking.h](bitpacking_h_docs.md)
- [bitpackingaligned.h](bitpackingaligned_h_docs.md)
- [bitpackinghelpers.h](bitpackinghelpers_h_docs.md)
- [bitpackingunaligned.h](bitpackingunaligned_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in headers

- `VarIntG8IU.h` - See full documentation
- `bitpacking.h` - See full documentation
- `bitpackingaligned.h` - See full documentation
- `bitpackinghelpers.h` - See full documentation
- `bitpackingunaligned.h` - See full documentation
- `blockpacking.h` - See full documentation
- `codecfactory.h` - See full documentation
- `codecs.h` - See full documentation
- `common.h` - See full documentation
- `compositecodec.h` - See full documentation

*...and 39 more files*

---


# src {#third_party-fastpfor-src}

# Documentation: src

## Overview

This folder contains 10 file(s).

**Path:** `third_party/fastpfor/src`

## Purpose

Source code directory containing the main implementation.

## Key Files

- [bitpacking.cpp](bitpacking_cpp_docs.md)
- [bitpackingaligned.cpp](bitpackingaligned_cpp_docs.md)
- [bitpackingunaligned.cpp](bitpackingunaligned_cpp_docs.md)
- [codecfactory.cpp](codecfactory_cpp_docs.md)
- [codecs.cpp](codecs_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in src

- `bitpacking.cpp` - See full documentation
- `bitpackingaligned.cpp` - See full documentation
- `bitpackingunaligned.cpp` - See full documentation
- `codecfactory.cpp` - See full documentation
- `codecs.cpp` - See full documentation
- `horizontalbitpacking.cpp` - See full documentation
- `simdbitpacking.cpp` - See full documentation
- `simdunalignedbitpacking.cpp` - See full documentation
- `streamvbyte.c` - See full documentation
- `varintdecode.c` - See full documentation

---


# ijma {#third_party-ijma}

# Documentation: ijma

## Overview

This folder contains 1 file(s).

**Path:** `third_party/ijma`

## Purpose

General purpose directory in the repository.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in ijma

- `CMakeLists.txt` - See full documentation

---


# include {#third_party-ijma-include}

# Documentation: include

## Overview

This folder contains 7 file(s).

**Path:** `third_party/ijma/include`

## Purpose

Header files and public interfaces.

## Key Files

- [analyzer.h](analyzer_h_docs.md)
- [ijma.h](ijma_h_docs.md)
- [jma_factory.h](jma_factory_h_docs.md)
- [knowledge.h](knowledge_h_docs.md)
- [mecab.h](mecab_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in include

- `analyzer.h` - See full documentation
- `ijma.h` - See full documentation
- `jma_factory.h` - See full documentation
- `knowledge.h` - See full documentation
- `mecab.h` - See full documentation
- `mecab_wrapper.h` - See full documentation
- `sentence.h` - See full documentation

---


# src {#third_party-ijma-src}

# Documentation: src

## Overview

This folder contains 30 file(s).

**Path:** `third_party/ijma/src`

## Purpose

Source code directory containing the main implementation.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in src

- `CMakeLists.txt` - See full documentation
- `analyzer.cpp` - See full documentation
- `char_table.cpp` - See full documentation
- `char_table.h` - See full documentation
- `config.h` - See full documentation
- `file_utils.h` - See full documentation
- `jma_analyzer.cpp` - See full documentation
- `jma_analyzer.h` - See full documentation
- `jma_ctype.cpp` - See full documentation
- `jma_ctype.h` - See full documentation

*...and 20 more files*

---


# libmecab {#third_party-ijma-src-libmecab}

# Documentation: libmecab

## Overview

This folder contains 46 file(s).

**Path:** `third_party/ijma/src/libmecab`

## Purpose

Library code and dependencies.

## Key Files

- [BSD](BSD_docs.md)
- [COPYING](COPYING_docs.md)
- [ConfigureChecks.cmake](ConfigureChecks_cmake_docs.md)
- [char_property.cpp](char_property_cpp_docs.md)
- [char_property.h](char_property_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with multiple diverse file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in libmecab

- `BSD` - See full documentation
- `COPYING` - See full documentation
- `ConfigureChecks.cmake` - See full documentation
- `char_property.cpp` - See full documentation
- `char_property.h` - See full documentation
- `common.h` - See full documentation
- `config.h` - See full documentation
- `config.h.in` - See full documentation
- `connector.cpp` - See full documentation
- `connector.h` - See full documentation

*...and 36 more files*

---


# minio-cpp {#third_party-minio-cpp}

# Documentation: minio-cpp

## Overview

This folder contains 2 file(s).

**Path:** `third_party/minio-cpp`

## Purpose

General purpose directory in the repository.

## Key Files

- [README.md](README_md_docs.md)
- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in minio-cpp

- `CMakeLists.txt` - See full documentation
- `README.md` - See full documentation

---


# miniocpp {#third_party-minio-cpp-include-miniocpp}

# Documentation: miniocpp

## Overview

This folder contains 15 file(s).

**Path:** `third_party/minio-cpp/include/miniocpp`

## Purpose

C/C++ source directory.

## Key Files

- [args.h](args_h_docs.md)
- [baseclient.h](baseclient_h_docs.md)
- [client.h](client_h_docs.md)
- [config.h](config_h_docs.md)
- [credentials.h](credentials_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in miniocpp

- `args.h` - See full documentation
- `baseclient.h` - See full documentation
- `client.h` - See full documentation
- `config.h` - See full documentation
- `credentials.h` - See full documentation
- `error.h` - See full documentation
- `http.h` - See full documentation
- `providers.h` - See full documentation
- `request.h` - See full documentation
- `response.h` - See full documentation

*...and 5 more files*

---


# src {#third_party-minio-cpp-src}

# Documentation: src

## Overview

This folder contains 14 file(s).

**Path:** `third_party/minio-cpp/src`

## Purpose

Source code directory containing the main implementation.

## Key Files

- [args.cc](args_cc_docs.md)
- [baseclient.cc](baseclient_cc_docs.md)
- [client.cc](client_cc_docs.md)
- [credentials.cc](credentials_cc_docs.md)
- [error.cc](error_cc_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in src

- `args.cc` - See full documentation
- `baseclient.cc` - See full documentation
- `client.cc` - See full documentation
- `credentials.cc` - See full documentation
- `error.cc` - See full documentation
- `http.cc` - See full documentation
- `providers.cc` - See full documentation
- `request.cc` - See full documentation
- `response.cc` - See full documentation
- `select.cc` - See full documentation

*...and 4 more files*

---


# mlas {#third_party-mlas}

# Documentation: mlas

## Overview

This folder contains 2 file(s).

**Path:** `third_party/mlas`

## Purpose

General purpose directory in the repository.

## Key Files

- [README.md](README_md_docs.md)
- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in mlas

- `CMakeLists.txt` - See full documentation
- `README.md` - See full documentation

---


# inc {#third_party-mlas-inc}

# Documentation: inc

## Overview

This folder contains 5 file(s).

**Path:** `third_party/mlas/inc`

## Purpose

C/C++ source directory.

## Key Files

- [mlas.h](mlas_h_docs.md)
- [mlas_float16.h](mlas_float16_h_docs.md)
- [mlas_gemm_postprocessor.h](mlas_gemm_postprocessor_h_docs.md)
- [mlas_q4.h](mlas_q4_h_docs.md)
- [mlas_qnbit.h](mlas_qnbit_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in inc

- `mlas.h` - See full documentation
- `mlas_float16.h` - See full documentation
- `mlas_gemm_postprocessor.h` - See full documentation
- `mlas_q4.h` - See full documentation
- `mlas_qnbit.h` - See full documentation

---


# lib {#third_party-mlas-lib}

# Documentation: lib

## Overview

This folder contains 64 file(s).

**Path:** `third_party/mlas/lib`

## Purpose

Library code and dependencies.

## Key Files

- [activate.cpp](activate_cpp_docs.md)
- [activate_fp16.cpp](activate_fp16_cpp_docs.md)
- [amx_common.h](amx_common_h_docs.md)
- [compute.cpp](compute_cpp_docs.md)
- [convolve.cpp](convolve_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in lib

- `activate.cpp` - See full documentation
- `activate_fp16.cpp` - See full documentation
- `amx_common.h` - See full documentation
- `compute.cpp` - See full documentation
- `convolve.cpp` - See full documentation
- `convsym.cpp` - See full documentation
- `dgemm.cpp` - See full documentation
- `dwconv.cpp` - See full documentation
- `erf.cpp` - See full documentation
- `fp16_common.h` - See full documentation

*...and 54 more files*

---


# aarch32 {#third_party-mlas-lib-aarch32}

# Documentation: aarch32

## Overview

This folder contains 2 file(s).

**Path:** `third_party/mlas/lib/aarch32`

## Purpose

C/C++ source directory.

## Key Files

- [QgemmU8X8KernelNeon.S](QgemmU8X8KernelNeon_S_docs.md)
- [asmmacro.h](asmmacro_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in aarch32

- `QgemmU8X8KernelNeon.S` - See full documentation
- `asmmacro.h` - See full documentation

---


# aarch64 {#third_party-mlas-lib-aarch64}

# Documentation: aarch64

## Overview

This folder contains 23 file(s).

**Path:** `third_party/mlas/lib/aarch64`

## Purpose

C/C++ source directory.

## Key Files

- [AssembleDotProduct.h](AssembleDotProduct_h_docs.md)
- [ConvSymS8KernelDot.S](ConvSymS8KernelDot_S_docs.md)
- [ConvSymS8KernelDotLd64.S](ConvSymS8KernelDotLd64_S_docs.md)
- [ConvSymS8KernelNeon.S](ConvSymS8KernelNeon_S_docs.md)
- [ConvSymU8KernelDot.S](ConvSymU8KernelDot_S_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in aarch64

- `AssembleDotProduct.h` - See full documentation
- `ConvSymS8KernelDot.S` - See full documentation
- `ConvSymS8KernelDotLd64.S` - See full documentation
- `ConvSymS8KernelNeon.S` - See full documentation
- `ConvSymU8KernelDot.S` - See full documentation
- `ConvSymU8KernelNeon.S` - See full documentation
- `DepthwiseQConvKernelSize9Neon.S` - See full documentation
- `DepthwiseQConvSymS8KernelNeon.S` - See full documentation
- `DepthwiseQConvSymU8KernelNeon.S` - See full documentation
- `HalfGemmKernelNeon.S` - See full documentation

*...and 13 more files*

---


# amd64 {#third_party-mlas-lib-amd64}

# Documentation: amd64

## Overview

This folder contains 54 file(s).

**Path:** `third_party/mlas/lib/amd64`

## Purpose

General purpose directory in the repository.

## Key Files

- [AssembleAvx512Vnni.inc](AssembleAvx512Vnni_inc_docs.md)
- [AssembleAvxVnni.inc](AssembleAvxVnni_inc_docs.md)
- [ConvSymKernelAvx2.asm](ConvSymKernelAvx2_asm_docs.md)
- [ConvSymKernelAvx512Core.asm](ConvSymKernelAvx512Core_asm_docs.md)
- [ConvSymKernelCommon.inc](ConvSymKernelCommon_inc_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in amd64

- `AssembleAvx512Vnni.inc` - See full documentation
- `AssembleAvxVnni.inc` - See full documentation
- `ConvSymKernelAvx2.asm` - See full documentation
- `ConvSymKernelAvx512Core.asm` - See full documentation
- `ConvSymKernelCommon.inc` - See full documentation
- `DgemmKernelAvx.asm` - See full documentation
- `DgemmKernelAvx512F.asm` - See full documentation
- `DgemmKernelCommon.inc` - See full documentation
- `DgemmKernelFma3.asm` - See full documentation
- `DgemmKernelSse2.asm` - See full documentation

*...and 44 more files*

---


# arm {#third_party-mlas-lib-arm}

# Documentation: arm

## Overview

This folder contains 1 file(s).

**Path:** `third_party/mlas/lib/arm`

## Purpose

C/C++ source directory.

## Key Files

- [sgemmc.cpp](sgemmc_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in arm

- `sgemmc.cpp` - See full documentation

---


# arm64 {#third_party-mlas-lib-arm64}

# Documentation: arm64

## Overview

This folder contains 19 file(s).

**Path:** `third_party/mlas/lib/arm64`

## Purpose

C/C++ source directory.

## Key Files

- [AssembleDotProduct.h](AssembleDotProduct_h_docs.md)
- [ConvSymS8KernelDot.asm](ConvSymS8KernelDot_asm_docs.md)
- [ConvSymS8KernelDotLd64.asm](ConvSymS8KernelDotLd64_asm_docs.md)
- [ConvSymS8KernelNeon.asm](ConvSymS8KernelNeon_asm_docs.md)
- [ConvSymU8KernelDot.asm](ConvSymU8KernelDot_asm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in arm64

- `AssembleDotProduct.h` - See full documentation
- `ConvSymS8KernelDot.asm` - See full documentation
- `ConvSymS8KernelDotLd64.asm` - See full documentation
- `ConvSymS8KernelNeon.asm` - See full documentation
- `ConvSymU8KernelDot.asm` - See full documentation
- `ConvSymU8KernelNeon.asm` - See full documentation
- `DepthwiseQConvKernelSize9Neon.asm` - See full documentation
- `DepthwiseQConvSymS8KernelNeon.asm` - See full documentation
- `DepthwiseQConvSymU8KernelNeon.asm` - See full documentation
- `HalfGemmKernelNeon.asm` - See full documentation

*...and 9 more files*

---


# arm64ec {#third_party-mlas-lib-arm64ec}

# Documentation: arm64ec

## Overview

This folder contains 2 file(s).

**Path:** `third_party/mlas/lib/arm64ec`

## Purpose

General purpose directory in the repository.

## Key Files

- [QgemmU8X8KernelNeon.asm](QgemmU8X8KernelNeon_asm_docs.md)
- [SgemmKernelNeon.asm](SgemmKernelNeon_asm_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in arm64ec

- `QgemmU8X8KernelNeon.asm` - See full documentation
- `SgemmKernelNeon.asm` - See full documentation

---


# i386 {#third_party-mlas-lib-i386}

# Documentation: i386

## Overview

This folder contains 4 file(s).

**Path:** `third_party/mlas/lib/i386`

## Purpose

General purpose directory in the repository.

## Key Files

- [SgemmKernelAvx.asm](SgemmKernelAvx_asm_docs.md)
- [SgemmKernelCommon.inc](SgemmKernelCommon_inc_docs.md)
- [SgemmKernelSse2.asm](SgemmKernelSse2_asm_docs.md)
- [mlasi.inc](mlasi_inc_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in i386

- `SgemmKernelAvx.asm` - See full documentation
- `SgemmKernelCommon.inc` - See full documentation
- `SgemmKernelSse2.asm` - See full documentation
- `mlasi.inc` - See full documentation

---


# avx {#third_party-mlas-lib-intrinsics-avx}

# Documentation: avx

## Overview

This folder contains 1 file(s).

**Path:** `third_party/mlas/lib/intrinsics/avx`

## Purpose

C/C++ source directory.

## Key Files

- [min_max_elements.cpp](min_max_elements_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in avx

- `min_max_elements.cpp` - See full documentation

---


# avx2 {#third_party-mlas-lib-intrinsics-avx2}

# Documentation: avx2

## Overview

This folder contains 2 file(s).

**Path:** `third_party/mlas/lib/intrinsics/avx2`

## Purpose

C/C++ source directory.

## Key Files

- [qdwconv_avx2.cpp](qdwconv_avx2_cpp_docs.md)
- [qladd_avx2.cpp](qladd_avx2_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in avx2

- `qdwconv_avx2.cpp` - See full documentation
- `qladd_avx2.cpp` - See full documentation

---


# avx512 {#third_party-mlas-lib-intrinsics-avx512}

# Documentation: avx512

## Overview

This folder contains 1 file(s).

**Path:** `third_party/mlas/lib/intrinsics/avx512`

## Purpose

C/C++ source directory.

## Key Files

- [quantize_avx512f.cpp](quantize_avx512f_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in avx512

- `quantize_avx512f.cpp` - See full documentation

---


# loongarch64 {#third_party-mlas-lib-loongarch64}

# Documentation: loongarch64

## Overview

This folder contains 20 file(s).

**Path:** `third_party/mlas/lib/loongarch64`

## Purpose

C/C++ source directory.

## Key Files

- [DgemmKernelCommon.h](DgemmKernelCommon_h_docs.md)
- [DgemmKernelLasx.S](DgemmKernelLasx_S_docs.md)
- [DgemmKernelLsx.S](DgemmKernelLsx_S_docs.md)
- [FgemmKernelCommon.h](FgemmKernelCommon_h_docs.md)
- [FgemmKernelLasxCommon.h](FgemmKernelLasxCommon_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in loongarch64

- `DgemmKernelCommon.h` - See full documentation
- `DgemmKernelLasx.S` - See full documentation
- `DgemmKernelLsx.S` - See full documentation
- `FgemmKernelCommon.h` - See full documentation
- `FgemmKernelLasxCommon.h` - See full documentation
- `FgemmKernelLsxCommon.h` - See full documentation
- `SconvKernelLasx.S` - See full documentation
- `SconvKernelLasxCommon.h` - See full documentation
- `SconvKernelLsx.S` - See full documentation
- `SconvKernelLsxCommon.h` - See full documentation

*...and 10 more files*

---


# power {#third_party-mlas-lib-power}

# Documentation: power

## Overview

This folder contains 10 file(s).

**Path:** `third_party/mlas/lib/power`

## Purpose

C/C++ source directory.

## Key Files

- [DgemmKernelPOWER10.cpp](DgemmKernelPOWER10_cpp_docs.md)
- [DgemmKernelPower.cpp](DgemmKernelPower_cpp_docs.md)
- [DgemmKernelpower.h](DgemmKernelpower_h_docs.md)
- [FgemmKernelpower.h](FgemmKernelpower_h_docs.md)
- [QuantizePower.cpp](QuantizePower_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in power

- `DgemmKernelPOWER10.cpp` - See full documentation
- `DgemmKernelPower.cpp` - See full documentation
- `DgemmKernelpower.h` - See full documentation
- `FgemmKernelpower.h` - See full documentation
- `QuantizePower.cpp` - See full documentation
- `QuantizePowerVSX.cpp` - See full documentation
- `SgemmKernelPOWER10.cpp` - See full documentation
- `SgemmKernelPower.cpp` - See full documentation
- `SgemmKernelpower.h` - See full documentation
- `qgemm_kernel_power10.cpp` - See full documentation

---


# scalar {#third_party-mlas-lib-scalar}

# Documentation: scalar

## Overview

This folder contains 3 file(s).

**Path:** `third_party/mlas/lib/scalar`

## Purpose

C/C++ source directory.

## Key Files

- [SconvDepthwiseKernelScalar.cpp](SconvDepthwiseKernelScalar_cpp_docs.md)
- [SgemmKernelScalar.cpp](SgemmKernelScalar_cpp_docs.md)
- [SgemvKernelScalar.cpp](SgemvKernelScalar_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in scalar

- `SconvDepthwiseKernelScalar.cpp` - See full documentation
- `SgemmKernelScalar.cpp` - See full documentation
- `SgemvKernelScalar.cpp` - See full documentation

---


# wasm_simd {#third_party-mlas-lib-wasm_simd}

# Documentation: wasm_simd

## Overview

This folder contains 2 file(s).

**Path:** `third_party/mlas/lib/wasm_simd`

## Purpose

C/C++ source directory.

## Key Files

- [SgemmKernelWasmSimd.cpp](SgemmKernelWasmSimd_cpp_docs.md)
- [SgemvKernelWasmSimd.cpp](SgemvKernelWasmSimd_cpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in wasm_simd

- `SgemmKernelWasmSimd.cpp` - See full documentation
- `SgemvKernelWasmSimd.cpp` - See full documentation

---


# x86 {#third_party-mlas-lib-x86}

# Documentation: x86

## Overview

This folder contains 4 file(s).

**Path:** `third_party/mlas/lib/x86`

## Purpose

C/C++ source directory.

## Key Files

- [SgemmKernelAvx.S](SgemmKernelAvx_S_docs.md)
- [SgemmKernelSse2.S](SgemmKernelSse2_S_docs.md)
- [asmmacro.h](asmmacro_h_docs.md)
- [x86.get_pc_thunk.S](x86_get_pc_thunk_S_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in x86

- `SgemmKernelAvx.S` - See full documentation
- `SgemmKernelSse2.S` - See full documentation
- `asmmacro.h` - See full documentation
- `x86.get_pc_thunk.S` - See full documentation

---


# x86_64 {#third_party-mlas-lib-x86_64}

# Documentation: x86_64

## Overview

This folder contains 55 file(s).

**Path:** `third_party/mlas/lib/x86_64`

## Purpose

C/C++ source directory.

## Key Files

- [AssembleAvx512Vnni.h](AssembleAvx512Vnni_h_docs.md)
- [AssembleAvxVnni.h](AssembleAvxVnni_h_docs.md)
- [ConvSymKernelAvx2.S](ConvSymKernelAvx2_S_docs.md)
- [ConvSymKernelAvx512Core.S](ConvSymKernelAvx512Core_S_docs.md)
- [ConvSymKernelCommon.h](ConvSymKernelCommon_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in x86_64

- `AssembleAvx512Vnni.h` - See full documentation
- `AssembleAvxVnni.h` - See full documentation
- `ConvSymKernelAvx2.S` - See full documentation
- `ConvSymKernelAvx512Core.S` - See full documentation
- `ConvSymKernelCommon.h` - See full documentation
- `DgemmKernelAvx.S` - See full documentation
- `DgemmKernelAvx512F.S` - See full documentation
- `DgemmKernelCommon.h` - See full documentation
- `DgemmKernelFma3.S` - See full documentation
- `DgemmKernelSse2.S` - See full documentation

*...and 45 more files*

---


# newpfor {#third_party-newpfor}

# Documentation: newpfor

## Overview

This folder contains 9 file(s).

**Path:** `third_party/newpfor`

## Purpose

C/C++ source directory.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in newpfor

- `CMakeLists.txt` - See full documentation
- `decompress_sse4.cpp` - See full documentation
- `decompress_sse4.h` - See full documentation
- `new_pfordelta_compressor.cpp` - See full documentation
- `new_pfordelta_compressor.h` - See full documentation
- `pack.h` - See full documentation
- `s9compressor.h` - See full documentation
- `unaligned_unpack.h` - See full documentation
- `unpack.h` - See full documentation

---


# opencc {#third_party-opencc}

# Documentation: opencc

## Overview

This folder contains 18 file(s).

**Path:** `third_party/opencc`

## Purpose

C/C++ source directory.

## Key Files

- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with multiple diverse file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in opencc

- `CMakeLists.txt` - See full documentation
- `config_reader.c` - See full documentation
- `config_reader.h` - See full documentation
- `converter.c` - See full documentation
- `converter.h` - See full documentation
- `dictionary_group.c` - See full documentation
- `dictionary_group.h` - See full documentation
- `dictionary_set.c` - See full documentation
- `dictionary_set.h` - See full documentation
- `encoding.c` - See full documentation

*...and 8 more files*

---


# dictionary {#third_party-opencc-dictionary}

# Documentation: dictionary

## Overview

This folder contains 6 file(s).

**Path:** `third_party/opencc/dictionary`

## Purpose

C/C++ source directory.

## Key Files

- [abstract.c](abstract_c_docs.md)
- [abstract.h](abstract_h_docs.md)
- [datrie.c](datrie_c_docs.md)
- [datrie.h](datrie_h_docs.md)
- [text.c](text_c_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in dictionary

- `abstract.c` - See full documentation
- `abstract.h` - See full documentation
- `datrie.c` - See full documentation
- `datrie.h` - See full documentation
- `text.c` - See full documentation
- `text.h` - See full documentation

---


# pgm {#third_party-pgm-include-pgm}

# Documentation: pgm

## Overview

This folder contains 6 file(s).

**Path:** `third_party/pgm/include/pgm`

## Purpose

C/C++ source directory.

## Key Files

- [morton_nd.hpp](morton_nd_hpp_docs.md)
- [pgm_index.hpp](pgm_index_hpp_docs.md)
- [pgm_index_dynamic.hpp](pgm_index_dynamic_hpp_docs.md)
- [pgm_index_variants.hpp](pgm_index_variants_hpp_docs.md)
- [piecewise_linear_model.hpp](piecewise_linear_model_hpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in pgm

- `morton_nd.hpp` - See full documentation
- `pgm_index.hpp` - See full documentation
- `pgm_index_dynamic.hpp` - See full documentation
- `pgm_index_variants.hpp` - See full documentation
- `piecewise_linear_model.hpp` - See full documentation
- `sdsl.hpp` - See full documentation

---


# spdlog {#third_party-spdlog}

# Documentation: spdlog

## Overview

This folder contains 1 file(s).

**Path:** `third_party/spdlog`

## Purpose

General purpose directory in the repository.

## Key Files

- [VERSION](VERSION_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in spdlog

- `VERSION` - See full documentation

---


# spdlog {#third_party-spdlog-include-spdlog}

# Documentation: spdlog

## Overview

This folder contains 17 file(s).

**Path:** `third_party/spdlog/include/spdlog`

## Purpose

C/C++ source directory.

## Key Files

- [async.h](async_h_docs.md)
- [async_logger-inl.h](async_logger-inl_h_docs.md)
- [async_logger.h](async_logger_h_docs.md)
- [common-inl.h](common-inl_h_docs.md)
- [common.h](common_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in spdlog

- `async.h` - See full documentation
- `async_logger-inl.h` - See full documentation
- `async_logger.h` - See full documentation
- `common-inl.h` - See full documentation
- `common.h` - See full documentation
- `formatter.h` - See full documentation
- `fwd.h` - See full documentation
- `logger-inl.h` - See full documentation
- `logger.h` - See full documentation
- `mdc.h` - See full documentation

*...and 7 more files*

---


# cfg {#third_party-spdlog-include-spdlog-cfg}

# Documentation: cfg

## Overview

This folder contains 4 file(s).

**Path:** `third_party/spdlog/include/spdlog/cfg`

## Purpose

C/C++ source directory.

## Key Files

- [argv.h](argv_h_docs.md)
- [env.h](env_h_docs.md)
- [helpers-inl.h](helpers-inl_h_docs.md)
- [helpers.h](helpers_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in cfg

- `argv.h` - See full documentation
- `env.h` - See full documentation
- `helpers-inl.h` - See full documentation
- `helpers.h` - See full documentation

---


# details {#third_party-spdlog-include-spdlog-details}

# Documentation: details

## Overview

This folder contains 27 file(s).

**Path:** `third_party/spdlog/include/spdlog/details`

## Purpose

C/C++ source directory.

## Key Files

- [backtracer-inl.h](backtracer-inl_h_docs.md)
- [backtracer.h](backtracer_h_docs.md)
- [circular_q.h](circular_q_h_docs.md)
- [console_globals.h](console_globals_h_docs.md)
- [file_helper-inl.h](file_helper-inl_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in details

- `backtracer-inl.h` - See full documentation
- `backtracer.h` - See full documentation
- `circular_q.h` - See full documentation
- `console_globals.h` - See full documentation
- `file_helper-inl.h` - See full documentation
- `file_helper.h` - See full documentation
- `fmt_helper.h` - See full documentation
- `log_msg-inl.h` - See full documentation
- `log_msg.h` - See full documentation
- `log_msg_buffer-inl.h` - See full documentation

*...and 17 more files*

---


# fmt {#third_party-spdlog-include-spdlog-fmt}

# Documentation: fmt

## Overview

This folder contains 8 file(s).

**Path:** `third_party/spdlog/include/spdlog/fmt`

## Purpose

C/C++ source directory.

## Key Files

- [bin_to_hex.h](bin_to_hex_h_docs.md)
- [chrono.h](chrono_h_docs.md)
- [compile.h](compile_h_docs.md)
- [fmt.h](fmt_h_docs.md)
- [ostr.h](ostr_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in fmt

- `bin_to_hex.h` - See full documentation
- `chrono.h` - See full documentation
- `compile.h` - See full documentation
- `fmt.h` - See full documentation
- `ostr.h` - See full documentation
- `ranges.h` - See full documentation
- `std.h` - See full documentation
- `xchar.h` - See full documentation

---


# bundled {#third_party-spdlog-include-spdlog-fmt-bundled}

# Documentation: bundled

## Overview

This folder contains 15 file(s).

**Path:** `third_party/spdlog/include/spdlog/fmt/bundled`

## Purpose

C/C++ source directory.

## Key Files

- [args.h](args_h_docs.md)
- [base.h](base_h_docs.md)
- [chrono.h](chrono_h_docs.md)
- [color.h](color_h_docs.md)
- [compile.h](compile_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in bundled

- `args.h` - See full documentation
- `base.h` - See full documentation
- `chrono.h` - See full documentation
- `color.h` - See full documentation
- `compile.h` - See full documentation
- `core.h` - See full documentation
- `fmt.license.rst` - See full documentation
- `format-inl.h` - See full documentation
- `format.h` - See full documentation
- `os.h` - See full documentation

*...and 5 more files*

---


# sinks {#third_party-spdlog-include-spdlog-sinks}

# Documentation: sinks

## Overview

This folder contains 34 file(s).

**Path:** `third_party/spdlog/include/spdlog/sinks`

## Purpose

C/C++ source directory.

## Key Files

- [android_sink.h](android_sink_h_docs.md)
- [ansicolor_sink-inl.h](ansicolor_sink-inl_h_docs.md)
- [ansicolor_sink.h](ansicolor_sink_h_docs.md)
- [base_sink-inl.h](base_sink-inl_h_docs.md)
- [base_sink.h](base_sink_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in sinks

- `android_sink.h` - See full documentation
- `ansicolor_sink-inl.h` - See full documentation
- `ansicolor_sink.h` - See full documentation
- `base_sink-inl.h` - See full documentation
- `base_sink.h` - See full documentation
- `basic_file_sink-inl.h` - See full documentation
- `basic_file_sink.h` - See full documentation
- `callback_sink.h` - See full documentation
- `daily_file_sink.h` - See full documentation
- `dist_sink.h` - See full documentation

*...and 24 more files*

---


# tomlplusplus {#third_party-tomlplusplus}

# Documentation: tomlplusplus

## Overview

This folder contains 1 file(s).

**Path:** `third_party/tomlplusplus`

## Purpose

C/C++ source directory.

## Key Files

- [toml.hpp](toml_hpp_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in tomlplusplus

- `toml.hpp` - See full documentation

---


# xor_singleheader {#third_party-xor_singleheader}

# Documentation: xor_singleheader

## Overview

This folder contains 2 file(s).

**Path:** `third_party/xor_singleheader`

## Purpose

General purpose directory in the repository.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in xor_singleheader

- `LICENSE` - See full documentation
- `README.md` - See full documentation

---


# include {#third_party-xor_singleheader-include}

# Documentation: include

## Overview

This folder contains 1 file(s).

**Path:** `third_party/xor_singleheader/include`

## Purpose

Header files and public interfaces.

## Key Files

- [binaryfusefilter.h](binaryfusefilter_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in include

- `binaryfusefilter.h` - See full documentation

---


# zsv {#third_party-zsv}

# Documentation: zsv

## Overview

This folder contains 5 file(s).

**Path:** `third_party/zsv`

## Purpose

General purpose directory in the repository.

## Key Files

- [README.md](README_md_docs.md)
- [CMakeLists.txt](CMakeLists_txt_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in zsv

- `AUTHORS` - See full documentation
- `BUILD.md` - See full documentation
- `CMakeLists.txt` - See full documentation
- `LICENSE` - See full documentation
- `README.md` - See full documentation

---


# include {#third_party-zsv-include}

# Documentation: include

## Overview

This folder contains 1 file(s).

**Path:** `third_party/zsv/include`

## Purpose

Header files and public interfaces.

## Key Files

- [zsv.h](zsv_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in include

- `zsv.h` - See full documentation

---


# zsv {#third_party-zsv-include-zsv}

# Documentation: zsv

## Overview

This folder contains 4 file(s).

**Path:** `third_party/zsv/include/zsv`

## Purpose

C/C++ source directory.

## Key Files

- [api.h](api_h_docs.md)
- [common.h](common_h_docs.md)
- [ext.h](ext_h_docs.md)
- [zsv_export.h](zsv_export_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in zsv

- `api.h` - See full documentation
- `common.h` - See full documentation
- `ext.h` - See full documentation
- `zsv_export.h` - See full documentation

---


# ext {#third_party-zsv-include-zsv-ext}

# Documentation: ext

## Overview

This folder contains 3 file(s).

**Path:** `third_party/zsv/include/zsv/ext`

## Purpose

C/C++ source directory.

## Key Files

- [implementation.h](implementation_h_docs.md)
- [implementation_private.h](implementation_private_h_docs.md)
- [sheet.h](sheet_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in ext

- `implementation.h` - See full documentation
- `implementation_private.h` - See full documentation
- `sheet.h` - See full documentation

---


# utils {#third_party-zsv-include-zsv-utils}

# Documentation: utils

## Overview

This folder contains 22 file(s).

**Path:** `third_party/zsv/include/zsv/utils`

## Purpose

C/C++ source directory.

## Key Files

- [arg.h](arg_h_docs.md)
- [cache.h](cache_h_docs.md)
- [clock.h](clock_h_docs.md)
- [compiler.h](compiler_h_docs.md)
- [db.h](db_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in utils

- `arg.h` - See full documentation
- `cache.h` - See full documentation
- `clock.h` - See full documentation
- `compiler.h` - See full documentation
- `db.h` - See full documentation
- `dirs.h` - See full documentation
- `dl.h` - See full documentation
- `err.h` - See full documentation
- `file.h` - See full documentation
- `jq.h` - See full documentation

*...and 12 more files*

---


# emcc {#third_party-zsv-include-zsv-utils-emcc}

# Documentation: emcc

## Overview

This folder contains 1 file(s).

**Path:** `third_party/zsv/include/zsv/utils/emcc`

## Purpose

C/C++ source directory.

## Key Files

- [fs_api.h](fs_api_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in emcc

- `fs_api.h` - See full documentation

---


# win {#third_party-zsv-include-zsv-utils-win}

# Documentation: win

## Overview

This folder contains 1 file(s).

**Path:** `third_party/zsv/include/zsv/utils/win`

## Purpose

C/C++ source directory.

## Key Files

- [dl.h](dl_h_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in win

- `dl.h` - See full documentation

---


# src {#third_party-zsv-src}

# Documentation: src

## Overview

This folder contains 6 file(s).

**Path:** `third_party/zsv/src`

## Purpose

Source code directory containing the main implementation.

## Key Files

- [vector_delim.c](vector_delim_c_docs.md)
- [zsv.c](zsv_c_docs.md)
- [zsv_internal.c](zsv_internal_c_docs.md)
- [zsv_scan_delim.c](zsv_scan_delim_c_docs.md)
- [zsv_scan_fixed.c](zsv_scan_fixed_c_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in src

- `vector_delim.c` - See full documentation
- `zsv.c` - See full documentation
- `zsv_internal.c` - See full documentation
- `zsv_scan_delim.c` - See full documentation
- `zsv_scan_fixed.c` - See full documentation
- `zsv_strencode.c` - See full documentation

---


# thrift {#thrift}

# Documentation: thrift

## Overview

This folder contains 2 file(s).

**Path:** `thrift`

## Purpose

General purpose directory in the repository.

## Key Files

- [infinity.thrift](infinity_thrift_docs.md)
- [peer_server.thrift](peer_server_thrift_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in thrift

- `infinity.thrift` - See full documentation
- `peer_server.thrift` - See full documentation

---


# tools {#tools}

# Documentation: tools

## Overview

This folder contains 52 file(s).

**Path:** `tools`

## Purpose

Development tools and utilities.

## Key Files

- [README.md](README_md_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a few related file types.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in tools

- `README.md` - See full documentation
- `clear_s3_bucket.py` - See full documentation
- `gdb.py` - See full documentation
- `generate_aggregate.py` - See full documentation
- `generate_big.py` - See full documentation
- `generate_big_point_query_test_fastroughfilter.py` - See full documentation
- `generate_big_sparse.py` - See full documentation
- `generate_bvecs.py` - See full documentation
- `generate_compact.py` - See full documentation
- `generate_csr.py` - See full documentation

*...and 42 more files*

---


# ci_tools {#tools-ci_tools}

# Documentation: ci_tools

## Overview

This folder contains 3 file(s).

**Path:** `tools/ci_tools`

## Purpose

Development tools and utilities.

## Key Files

- [check_benchmark_result.py](check_benchmark_result_py_docs.md)
- [check_multiple_benchmark_result.py](check_multiple_benchmark_result_py_docs.md)
- [collect_multiple_benchmark_result.py](collect_multiple_benchmark_result_py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in ci_tools

- `check_benchmark_result.py` - See full documentation
- `check_multiple_benchmark_result.py` - See full documentation
- `collect_multiple_benchmark_result.py` - See full documentation

---


# generate_util {#tools-generate_util}

# Documentation: generate_util

## Overview

This folder contains 3 file(s).

**Path:** `tools/generate_util`

## Purpose

Python module directory.

## Key Files

- [__init__.py](__init___py_docs.md)

## Architecture Notes

This directory is part of the overall repository structure.

**Organization:** Files are organized with a single file type.

**Integration:** See parent folder documentation for how this fits into the larger system.


---
*Generated by Repo Book Generator v1.0.0*



## Files in generate_util

- `__init__.py` - See full documentation
- `format_data.py` - See full documentation
- `generate_sparse_data.py` - See full documentation

---


---

*End of Comprehensive Book*

*Generated by Repo Book Generator v1.0.0*
