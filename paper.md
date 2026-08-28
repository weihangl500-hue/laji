# 完全异构的编码缓存问题研究

> Full-paper Chinese-English side-by-side reader generated from main.pdf with the nature-reader workflow.
> Source format: selectable-text PDF (pdf-text), 162 PDF pages. Page references below use the PDF page index.
> English is a local MarianMT/OPUS machine-translation draft for reading support, not publication-ready prose. Original Chinese, equations, figures and tables remain the source of truth.

## Reader conventions

- Each page has a stable PDF page N anchor. Every text block is linked to its source page and bounding box in source_map.json.
- Equations are shown as original page crops because the PDF text layer does not expose reliable LaTeX. Their confidence is marked low.
- Figure and table images are original page-faithful crops. Extracted table rows are listed bilingually below the corresponding table card when available.

## Terminology ledger

| 中文 | English |
| --- | --- |
| 编码缓存 | coded caching |
| 完全异构 | fully heterogeneous |
| 用户缓存容量 | user cache capacity |
| 放置阶段 | placement phase |
| 传输阶段 | delivery phase |
| 编码多播 | coded multicasting |
| 峰值传输速率 | peak transmission rate |
| 平均传输速率 | average transmission rate |
| 期望传输速率 | expected transmission rate |
| 熵空间 | entropy space |
| 香农型不等式 | Shannon-type inequalities |
| 面点转换 | H-to-V representation conversion |
| 对偶描述法 | dual description method |
| 生成元 | generator |
| 可达性 | achievability |
| 逆定理 | converse |
| 安全性约束 | security constraint |
| 互信息 | mutual information |
| 每请求容量区域 | per-request capacity region (PRCR) |
| Benson 算法 | Benson's algorithm |
| 计算机辅助 | computer-aided |

## 公式索引

- [E001](#E001) · PDF p.29 · original equation crop
- [E002](#E002) · PDF p.30 · original equation crop
- [E003](#E003) · PDF p.30 · original equation crop
- [E004](#E004) · PDF p.30 · original equation crop
- [E005](#E005) · PDF p.30 · original equation crop
- [E006](#E006) · PDF p.30 · original equation crop
- [E007](#E007) · PDF p.31 · original equation crop
- [E008](#E008) · PDF p.31 · original equation crop
- [E009](#E009) · PDF p.31 · original equation crop
- [E010](#E010) · PDF p.32 · original equation crop
- [E011](#E011) · PDF p.32 · original equation crop
- [E012](#E012) · PDF p.32 · original equation crop
- [E013](#E013) · PDF p.32 · original equation crop
- [E014](#E014) · PDF p.32 · original equation crop
- [E015](#E015) · PDF p.32 · original equation crop
- [E016](#E016) · PDF p.32 · original equation crop
- [E017](#E017) · PDF p.32 · original equation crop
- [E018](#E018) · PDF p.32 · original equation crop
- [E019](#E019) · PDF p.32 · original equation crop
- [E020](#E020) · PDF p.33 · original equation crop
- [E021](#E021) · PDF p.33 · original equation crop
- [E022](#E022) · PDF p.33 · original equation crop
- [E023](#E023) · PDF p.33 · original equation crop
- [E024](#E024) · PDF p.33 · original equation crop
- [E025](#E025) · PDF p.34 · original equation crop
- [E026](#E026) · PDF p.34 · original equation crop
- [E027](#E027) · PDF p.34 · original equation crop
- [E028](#E028) · PDF p.34 · original equation crop
- [E029](#E029) · PDF p.34 · original equation crop
- [E030](#E030) · PDF p.34 · original equation crop
- [E031](#E031) · PDF p.34 · original equation crop
- [E032](#E032) · PDF p.35 · original equation crop
- [E033](#E033) · PDF p.35 · original equation crop
- [E034](#E034) · PDF p.35 · original equation crop
- [E035](#E035) · PDF p.35 · original equation crop
- [E036](#E036) · PDF p.35 · original equation crop
- [E037](#E037) · PDF p.35 · original equation crop
- [E038](#E038) · PDF p.35 · original equation crop
- [E039](#E039) · PDF p.36 · original equation crop
- [E040](#E040) · PDF p.36 · original equation crop
- [E041](#E041) · PDF p.36 · original equation crop
- [E042](#E042) · PDF p.36 · original equation crop
- [E043](#E043) · PDF p.36 · original equation crop
- [E044](#E044) · PDF p.36 · original equation crop
- [E045](#E045) · PDF p.36 · original equation crop
- [E046](#E046) · PDF p.38 · original equation crop
- [E047](#E047) · PDF p.38 · original equation crop
- [E048](#E048) · PDF p.38 · original equation crop
- [E049](#E049) · PDF p.38 · original equation crop
- [E050](#E050) · PDF p.38 · original equation crop
- [E051](#E051) · PDF p.39 · original equation crop
- [E052](#E052) · PDF p.39 · original equation crop
- [E053](#E053) · PDF p.39 · original equation crop
- [E054](#E054) · PDF p.39 · original equation crop
- [E055](#E055) · PDF p.39 · original equation crop
- [E056](#E056) · PDF p.39 · original equation crop
- [E057](#E057) · PDF p.39 · original equation crop
- [E058](#E058) · PDF p.39 · original equation crop
- [E059](#E059) · PDF p.39 · original equation crop
- [E060](#E060) · PDF p.39 · original equation crop
- [E061](#E061) · PDF p.39 · original equation crop
- [E062](#E062) · PDF p.42 · original equation crop
- [E063](#E063) · PDF p.42 · original equation crop
- [E064](#E064) · PDF p.42 · original equation crop
- [E065](#E065) · PDF p.42 · original equation crop
- [E066](#E066) · PDF p.42 · original equation crop
- [E067](#E067) · PDF p.42 · original equation crop
- [E068](#E068) · PDF p.42 · original equation crop
- [E069](#E069) · PDF p.42 · original equation crop
- [E070](#E070) · PDF p.42 · original equation crop
- [E071](#E071) · PDF p.42 · original equation crop
- [E072](#E072) · PDF p.43 · original equation crop
- [E073](#E073) · PDF p.43 · original equation crop
- [E074](#E074) · PDF p.43 · original equation crop
- [E075](#E075) · PDF p.43 · original equation crop
- [E076](#E076) · PDF p.43 · original equation crop
- [E077](#E077) · PDF p.43 · original equation crop
- [E078](#E078) · PDF p.43 · original equation crop
- [E079](#E079) · PDF p.43 · original equation crop
- [E080](#E080) · PDF p.44 · original equation crop
- [E081](#E081) · PDF p.44 · original equation crop
- [E082](#E082) · PDF p.44 · original equation crop
- [E083](#E083) · PDF p.48 · original equation crop
- [E084](#E084) · PDF p.48 · original equation crop
- [E085](#E085) · PDF p.48 · original equation crop
- [E086](#E086) · PDF p.49 · original equation crop
- [E087](#E087) · PDF p.49 · original equation crop
- [E088](#E088) · PDF p.49 · original equation crop
- [E089](#E089) · PDF p.49 · original equation crop
- [E090](#E090) · PDF p.50 · original equation crop
- [E091](#E091) · PDF p.50 · original equation crop
- [E092](#E092) · PDF p.50 · original equation crop
- [E093](#E093) · PDF p.50 · original equation crop
- [E094](#E094) · PDF p.50 · original equation crop
- [E095](#E095) · PDF p.50 · original equation crop
- [E096](#E096) · PDF p.50 · original equation crop
- [E097](#E097) · PDF p.50 · original equation crop
- [E098](#E098) · PDF p.50 · original equation crop
- [E099](#E099) · PDF p.50 · original equation crop
- [E100](#E100) · PDF p.50 · original equation crop
- [E101](#E101) · PDF p.50 · original equation crop
- [E102](#E102) · PDF p.50 · original equation crop
- [E103](#E103) · PDF p.50 · original equation crop
- [E104](#E104) · PDF p.51 · original equation crop
- [E105](#E105) · PDF p.51 · original equation crop
- [E106](#E106) · PDF p.51 · original equation crop
- [E107](#E107) · PDF p.51 · original equation crop
- [E108](#E108) · PDF p.51 · original equation crop
- [E109](#E109) · PDF p.51 · original equation crop
- [E110](#E110) · PDF p.51 · original equation crop
- [E111](#E111) · PDF p.51 · original equation crop
- [E112](#E112) · PDF p.51 · original equation crop
- [E113](#E113) · PDF p.51 · original equation crop
- [E114](#E114) · PDF p.51 · original equation crop
- [E115](#E115) · PDF p.51 · original equation crop
- [E116](#E116) · PDF p.51 · original equation crop
- [E117](#E117) · PDF p.51 · original equation crop
- [E118](#E118) · PDF p.51 · original equation crop
- [E119](#E119) · PDF p.51 · original equation crop
- [E120](#E120) · PDF p.51 · original equation crop
- [E121](#E121) · PDF p.51 · original equation crop
- [E122](#E122) · PDF p.51 · original equation crop
- [E123](#E123) · PDF p.51 · original equation crop
- [E124](#E124) · PDF p.52 · original equation crop
- [E125](#E125) · PDF p.52 · original equation crop
- [E126](#E126) · PDF p.52 · original equation crop
- [E127](#E127) · PDF p.52 · original equation crop
- [E128](#E128) · PDF p.52 · original equation crop
- [E129](#E129) · PDF p.52 · original equation crop
- [E130](#E130) · PDF p.52 · original equation crop
- [E131](#E131) · PDF p.52 · original equation crop
- [E132](#E132) · PDF p.52 · original equation crop
- [E133](#E133) · PDF p.52 · original equation crop
- [E134](#E134) · PDF p.52 · original equation crop
- [E135](#E135) · PDF p.52 · original equation crop
- [E136](#E136) · PDF p.52 · original equation crop
- [E137](#E137) · PDF p.52 · original equation crop
- [E138](#E138) · PDF p.52 · original equation crop
- [E139](#E139) · PDF p.52 · original equation crop
- [E140](#E140) · PDF p.52 · original equation crop
- [E141](#E141) · PDF p.53 · original equation crop
- [E142](#E142) · PDF p.53 · original equation crop
- [E143](#E143) · PDF p.53 · original equation crop
- [E144](#E144) · PDF p.53 · original equation crop
- [E145](#E145) · PDF p.53 · original equation crop
- [E146](#E146) · PDF p.53 · original equation crop
- [E147](#E147) · PDF p.53 · original equation crop
- [E148](#E148) · PDF p.53 · original equation crop
- [E149](#E149) · PDF p.53 · original equation crop
- [E150](#E150) · PDF p.53 · original equation crop
- [E151](#E151) · PDF p.53 · original equation crop
- [E152](#E152) · PDF p.53 · original equation crop
- [E153](#E153) · PDF p.53 · original equation crop
- [E154](#E154) · PDF p.53 · original equation crop
- [E155](#E155) · PDF p.53 · original equation crop
- [E156](#E156) · PDF p.53 · original equation crop
- [E157](#E157) · PDF p.54 · original equation crop
- [E158](#E158) · PDF p.54 · original equation crop
- [E159](#E159) · PDF p.54 · original equation crop
- [E160](#E160) · PDF p.54 · original equation crop
- [E161](#E161) · PDF p.54 · original equation crop
- [E162](#E162) · PDF p.54 · original equation crop
- [E163](#E163) · PDF p.54 · original equation crop
- [E164](#E164) · PDF p.54 · original equation crop
- [E165](#E165) · PDF p.54 · original equation crop
- [E166](#E166) · PDF p.54 · original equation crop
- [E167](#E167) · PDF p.54 · original equation crop
- [E168](#E168) · PDF p.54 · original equation crop
- [E169](#E169) · PDF p.54 · original equation crop
- [E170](#E170) · PDF p.54 · original equation crop
- [E171](#E171) · PDF p.54 · original equation crop
- [E172](#E172) · PDF p.54 · original equation crop
- [E173](#E173) · PDF p.55 · original equation crop
- [E174](#E174) · PDF p.55 · original equation crop
- [E175](#E175) · PDF p.55 · original equation crop
- [E176](#E176) · PDF p.56 · original equation crop
- [E177](#E177) · PDF p.56 · original equation crop
- [E178](#E178) · PDF p.56 · original equation crop
- [E179](#E179) · PDF p.56 · original equation crop
- [E180](#E180) · PDF p.56 · original equation crop
- [E181](#E181) · PDF p.56 · original equation crop
- [E182](#E182) · PDF p.56 · original equation crop
- [E183](#E183) · PDF p.56 · original equation crop
- [E184](#E184) · PDF p.56 · original equation crop
- [E185](#E185) · PDF p.57 · original equation crop
- [E186](#E186) · PDF p.57 · original equation crop
- [E187](#E187) · PDF p.57 · original equation crop
- [E188](#E188) · PDF p.57 · original equation crop
- [E189](#E189) · PDF p.57 · original equation crop
- [E190](#E190) · PDF p.57 · original equation crop
- [E191](#E191) · PDF p.57 · original equation crop
- [E192](#E192) · PDF p.59 · original equation crop
- [E193](#E193) · PDF p.59 · original equation crop
- [E194](#E194) · PDF p.59 · original equation crop
- [E195](#E195) · PDF p.60 · original equation crop
- [E196](#E196) · PDF p.60 · original equation crop
- [E197](#E197) · PDF p.60 · original equation crop
- [E198](#E198) · PDF p.60 · original equation crop
- [E199](#E199) · PDF p.60 · original equation crop
- [E200](#E200) · PDF p.60 · original equation crop
- [E201](#E201) · PDF p.60 · original equation crop
- [E202](#E202) · PDF p.60 · original equation crop
- [E203](#E203) · PDF p.61 · original equation crop
- [E204](#E204) · PDF p.61 · original equation crop
- [E205](#E205) · PDF p.61 · original equation crop
- [E206](#E206) · PDF p.61 · original equation crop
- [E207](#E207) · PDF p.61 · original equation crop
- [E208](#E208) · PDF p.61 · original equation crop
- [E209](#E209) · PDF p.61 · original equation crop
- [E210](#E210) · PDF p.62 · original equation crop
- [E211](#E211) · PDF p.62 · original equation crop
- [E212](#E212) · PDF p.62 · original equation crop
- [E213](#E213) · PDF p.62 · original equation crop
- [E214](#E214) · PDF p.62 · original equation crop
- [E215](#E215) · PDF p.62 · original equation crop
- [E216](#E216) · PDF p.63 · original equation crop
- [E217](#E217) · PDF p.63 · original equation crop
- [E218](#E218) · PDF p.63 · original equation crop
- [E219](#E219) · PDF p.63 · original equation crop
- [E220](#E220) · PDF p.63 · original equation crop
- [E221](#E221) · PDF p.63 · original equation crop
- [E222](#E222) · PDF p.63 · original equation crop
- [E223](#E223) · PDF p.64 · original equation crop
- [E224](#E224) · PDF p.64 · original equation crop
- [E225](#E225) · PDF p.65 · original equation crop
- [E226](#E226) · PDF p.65 · original equation crop
- [E227](#E227) · PDF p.66 · original equation crop
- [E228](#E228) · PDF p.66 · original equation crop
- [E229](#E229) · PDF p.67 · original equation crop
- [E230](#E230) · PDF p.67 · original equation crop
- [E231](#E231) · PDF p.67 · original equation crop
- [E232](#E232) · PDF p.69 · original equation crop
- [E233](#E233) · PDF p.69 · original equation crop
- [E234](#E234) · PDF p.69 · original equation crop
- [E235](#E235) · PDF p.69 · original equation crop
- [E236](#E236) · PDF p.69 · original equation crop
- [E237](#E237) · PDF p.69 · original equation crop
- [E238](#E238) · PDF p.69 · original equation crop
- [E239](#E239) · PDF p.69 · original equation crop
- [E240](#E240) · PDF p.70 · original equation crop
- [E241](#E241) · PDF p.72 · original equation crop
- [E242](#E242) · PDF p.97 · original equation crop
- [E243](#E243) · PDF p.98 · original equation crop
- [E244](#E244) · PDF p.99 · original equation crop
- [E245](#E245) · PDF p.99 · original equation crop
- [E246](#E246) · PDF p.99 · original equation crop
- [E247](#E247) · PDF p.100 · original equation crop
- [E248](#E248) · PDF p.100 · original equation crop
- [E249](#E249) · PDF p.100 · original equation crop
- [E250](#E250) · PDF p.100 · original equation crop
- [E251](#E251) · PDF p.100 · original equation crop
- [E252](#E252) · PDF p.100 · original equation crop
- [E253](#E253) · PDF p.100 · original equation crop
- [E254](#E254) · PDF p.100 · original equation crop
- [E255](#E255) · PDF p.100 · original equation crop
- [E256](#E256) · PDF p.100 · original equation crop
- [E257](#E257) · PDF p.101 · original equation crop
- [E258](#E258) · PDF p.101 · original equation crop
- [E259](#E259) · PDF p.101 · original equation crop
- [E260](#E260) · PDF p.101 · original equation crop
- [E261](#E261) · PDF p.102 · original equation crop
- [E262](#E262) · PDF p.102 · original equation crop
- [E263](#E263) · PDF p.102 · original equation crop
- [E264](#E264) · PDF p.102 · original equation crop
- [E265](#E265) · PDF p.102 · original equation crop
- [E266](#E266) · PDF p.102 · original equation crop
- [E267](#E267) · PDF p.102 · original equation crop
- [E268](#E268) · PDF p.102 · original equation crop
- [E269](#E269) · PDF p.103 · original equation crop
- [E270](#E270) · PDF p.103 · original equation crop
- [E271](#E271) · PDF p.104 · original equation crop
- [E272](#E272) · PDF p.104 · original equation crop
- [E273](#E273) · PDF p.104 · original equation crop
- [E274](#E274) · PDF p.104 · original equation crop
- [E275](#E275) · PDF p.105 · original equation crop
- [E276](#E276) · PDF p.105 · original equation crop
- [E277](#E277) · PDF p.105 · original equation crop
- [E278](#E278) · PDF p.105 · original equation crop
- [E279](#E279) · PDF p.106 · original equation crop
- [E280](#E280) · PDF p.106 · original equation crop
- [E281](#E281) · PDF p.106 · original equation crop
- [E282](#E282) · PDF p.106 · original equation crop
- [E283](#E283) · PDF p.107 · original equation crop
- [E284](#E284) · PDF p.107 · original equation crop
- [E285](#E285) · PDF p.108 · original equation crop
- [E286](#E286) · PDF p.108 · original equation crop
- [E287](#E287) · PDF p.108 · original equation crop
- [E288](#E288) · PDF p.108 · original equation crop
- [E289](#E289) · PDF p.109 · original equation crop
- [E290](#E290) · PDF p.109 · original equation crop
- [E291](#E291) · PDF p.109 · original equation crop
- [E292](#E292) · PDF p.109 · original equation crop
- [E293](#E293) · PDF p.110 · original equation crop
- [E294](#E294) · PDF p.110 · original equation crop
- [E295](#E295) · PDF p.110 · original equation crop
- [E296](#E296) · PDF p.111 · original equation crop
- [E297](#E297) · PDF p.111 · original equation crop
- [E298](#E298) · PDF p.111 · original equation crop
- [E299](#E299) · PDF p.112 · original equation crop
- [E300](#E300) · PDF p.112 · original equation crop
- [E301](#E301) · PDF p.112 · original equation crop
- [E302](#E302) · PDF p.112 · original equation crop
- [E303](#E303) · PDF p.113 · original equation crop
- [E304](#E304) · PDF p.113 · original equation crop
- [E305](#E305) · PDF p.116 · original equation crop
- [E306](#E306) · PDF p.117 · original equation crop
- [E307](#E307) · PDF p.117 · original equation crop
- [E308](#E308) · PDF p.117 · original equation crop
- [E309](#E309) · PDF p.117 · original equation crop
- [E310](#E310) · PDF p.118 · original equation crop
- [E311](#E311) · PDF p.118 · original equation crop
- [E312](#E312) · PDF p.118 · original equation crop
- [E313](#E313) · PDF p.118 · original equation crop
- [E314](#E314) · PDF p.119 · original equation crop
- [E315](#E315) · PDF p.119 · original equation crop
- [E316](#E316) · PDF p.119 · original equation crop
- [E317](#E317) · PDF p.119 · original equation crop
- [E318](#E318) · PDF p.119 · original equation crop
- [E319](#E319) · PDF p.119 · original equation crop
- [E320](#E320) · PDF p.119 · original equation crop
- [E321](#E321) · PDF p.119 · original equation crop
- [E322](#E322) · PDF p.119 · original equation crop
- [E323](#E323) · PDF p.119 · original equation crop
- [E324](#E324) · PDF p.119 · original equation crop
- [E325](#E325) · PDF p.120 · original equation crop
- [E326](#E326) · PDF p.120 · original equation crop
- [E327](#E327) · PDF p.120 · original equation crop
- [E328](#E328) · PDF p.120 · original equation crop
- [E329](#E329) · PDF p.120 · original equation crop
- [E330](#E330) · PDF p.120 · original equation crop
- [E331](#E331) · PDF p.121 · original equation crop
- [E332](#E332) · PDF p.121 · original equation crop
- [E333](#E333) · PDF p.121 · original equation crop
- [E334](#E334) · PDF p.121 · original equation crop
- [E335](#E335) · PDF p.121 · original equation crop
- [E336](#E336) · PDF p.121 · original equation crop
- [E337](#E337) · PDF p.122 · original equation crop
- [E338](#E338) · PDF p.122 · original equation crop
- [E339](#E339) · PDF p.122 · original equation crop
- [E340](#E340) · PDF p.122 · original equation crop
- [E341](#E341) · PDF p.122 · original equation crop
- [E342](#E342) · PDF p.122 · original equation crop
- [E343](#E343) · PDF p.125 · original equation crop
- [E344](#E344) · PDF p.125 · original equation crop
- [E345](#E345) · PDF p.127 · original equation crop
- [E346](#E346) · PDF p.127 · original equation crop
- [E347](#E347) · PDF p.127 · original equation crop
- [E348](#E348) · PDF p.127 · original equation crop
- [E349](#E349) · PDF p.127 · original equation crop
- [E350](#E350) · PDF p.127 · original equation crop
- [E351](#E351) · PDF p.127 · original equation crop
- [E352](#E352) · PDF p.127 · original equation crop
- [E353](#E353) · PDF p.127 · original equation crop
- [E354](#E354) · PDF p.127 · original equation crop
- [E355](#E355) · PDF p.127 · original equation crop
- [E356](#E356) · PDF p.127 · original equation crop
- [E357](#E357) · PDF p.127 · original equation crop
- [E358](#E358) · PDF p.127 · original equation crop
- [E359](#E359) · PDF p.127 · original equation crop
- [E360](#E360) · PDF p.128 · original equation crop
- [E361](#E361) · PDF p.128 · original equation crop
- [E362](#E362) · PDF p.128 · original equation crop
- [E363](#E363) · PDF p.128 · original equation crop
- [E364](#E364) · PDF p.128 · original equation crop
- [E365](#E365) · PDF p.128 · original equation crop
- [E366](#E366) · PDF p.128 · original equation crop
- [E367](#E367) · PDF p.128 · original equation crop
- [E368](#E368) · PDF p.128 · original equation crop
- [E369](#E369) · PDF p.128 · original equation crop
- [E370](#E370) · PDF p.128 · original equation crop
- [E371](#E371) · PDF p.128 · original equation crop
- [E372](#E372) · PDF p.128 · original equation crop
- [E373](#E373) · PDF p.128 · original equation crop
- [E374](#E374) · PDF p.128 · original equation crop
- [E375](#E375) · PDF p.128 · original equation crop
- [E376](#E376) · PDF p.128 · original equation crop
- [E377](#E377) · PDF p.128 · original equation crop
- [E378](#E378) · PDF p.128 · original equation crop
- [E379](#E379) · PDF p.128 · original equation crop
- [E380](#E380) · PDF p.128 · original equation crop
- [E381](#E381) · PDF p.128 · original equation crop
- [E382](#E382) · PDF p.128 · original equation crop
- [E383](#E383) · PDF p.128 · original equation crop
- [E384](#E384) · PDF p.128 · original equation crop
- [E385](#E385) · PDF p.128 · original equation crop
- [E386](#E386) · PDF p.128 · original equation crop
- [E387](#E387) · PDF p.128 · original equation crop
- [E388](#E388) · PDF p.129 · original equation crop
- [E389](#E389) · PDF p.129 · original equation crop
- [E390](#E390) · PDF p.129 · original equation crop
- [E391](#E391) · PDF p.129 · original equation crop
- [E392](#E392) · PDF p.129 · original equation crop
- [E393](#E393) · PDF p.129 · original equation crop
- [E394](#E394) · PDF p.129 · original equation crop
- [E395](#E395) · PDF p.129 · original equation crop
- [E396](#E396) · PDF p.129 · original equation crop
- [E397](#E397) · PDF p.129 · original equation crop
- [E398](#E398) · PDF p.129 · original equation crop
- [E399](#E399) · PDF p.129 · original equation crop
- [E400](#E400) · PDF p.129 · original equation crop
- [E401](#E401) · PDF p.129 · original equation crop
- [E402](#E402) · PDF p.129 · original equation crop
- [E403](#E403) · PDF p.129 · original equation crop
- [E404](#E404) · PDF p.129 · original equation crop
- [E405](#E405) · PDF p.129 · original equation crop
- [E406](#E406) · PDF p.129 · original equation crop
- [E407](#E407) · PDF p.129 · original equation crop
- [E408](#E408) · PDF p.129 · original equation crop
- [E409](#E409) · PDF p.129 · original equation crop
- [E410](#E410) · PDF p.130 · original equation crop
- [E411](#E411) · PDF p.130 · original equation crop
- [E412](#E412) · PDF p.130 · original equation crop
- [E413](#E413) · PDF p.158 · original equation crop
- [E414](#E414) · PDF p.159 · original equation crop
- [E415](#E415) · PDF p.159 · original equation crop
- [E416](#E416) · PDF p.160 · original equation crop
- [E417](#E417) · PDF p.160 · original equation crop

<a id="pdf-page-1"></a>
## PDF page 1

<a id="S001"></a>
**Original · PDF p.1:** 学校代码: 10286 分 类 号: TN911.2 密 级: 内部 U D C: 621.39 学 号:
**English:** School code: 1028686 Class sub-Cate code: TN911.2 Class No: TN911.2 Class code: TN911.2 Class: Internal UD C: 621.39 School No. 621.39 School No. 621.39 School No. 621.39 School No. 621.39 School No. 621.39 School No. 621.39 School No. 621.39 School No. 621.39 School No. 621.39 School No. 621.39 School No. 621.39 School No.

<a id="S002"></a>
**Original · PDF p.1:** 完全异构的编码缓存问题研究
**English:** Encode-code-co-ac C R study studies on the encode-cocode cache of a complete isomer-a completely isomer-a completely isomer enco code-co-code-cosyt-a completely isomer enco code-co-ac C R study on the problem of ents study studies of encode-ac C problems studies of full-sa entirely isomer-a completely isomer-asal whole-sa whole isomer en enc C questions Q Re for study studies on en of en-ac C problems studies of en on full ensal complete isa completely isalalals whole iss whole isals whole ass whole ens en code en c problem Re studies on en problem of en

<a id="S003"></a>
**Original · PDF p.1:** 研究生姓名:
**English:** P graduate student name: P graduate student name: P graduate student name: P graduate student name:

<a id="S004"></a>
**Original · PDF p.1:** 导师姓名:
**English:** Lead teacher 's name: teacher 's name: teacher 's name: teacher 's name:

<a id="S005"></a>
**Original · PDF p.1:** 申请学位类别 工学硕士 学位授予单位 东南大学
**English:** Category of application for degree, master's degree in technical sciences, master's degree in industrial sciences, master's degree award, institution of award, University of South-East-East South-East-East South-East University, University of the South-East-East South-East-East South-East South-East University, University of the South-East-East-East-East South-East South-East University, University of the South-East-East South-East University, University of the South-East-East South-East

<a id="S006"></a>
**Original · PDF p.1:** 一级学科名称 信息与通信工程 论文答辩日期 2026 年4 月28 日
**English:** Name of the first level of discipline, first level of subject, Information and communication Engineering in Information and Communication Technology, date of reply to thesis of the date of reply 28 April 2026 28 April 20 26 28 April 28 date 28

<a id="S007"></a>
**Original · PDF p.1:** 二级学科名称 信息与通信工程 学位授予日期
**English:** Name of second-level discipline (second-level) Name of second-degree discipline Name of second-degree discipline Name of second-level discipline Name of second-level discipline Name of second-level disciplines Name of second discipline Name of second disciplines Name of second-level disciplines Name of second-level of second disciplines Name of second-level of second disciplines Name of second-level of second disciplines Name of the second disciplines of the Info and communication engineering of information and communication Communications Engineering of Information and Communications Engineering degree awarded date of award date of degree in Information and Communications Engineering, Information and Communications and Information and Communications

<a id="S008"></a>
**Original · PDF p.1:** 答辩委员会主席 评 阅 人
**English:** The Chairman of the Committee of Defence of the Chairman of the Committee shall make a comment on the Chairman ' s statement made by the Chairman of the Committee.

<a id="S009"></a>
**Original · PDF p.1:** 2026 年5 月17 日
**English:** 17 May 2026 17 May 20 26 17


<a id="pdf-page-2"></a>
## PDF page 2


<a id="pdf-page-3"></a>
## PDF page 3

<a id="S010"></a>
**Original · PDF p.3:** 完全异构的编码缓存问题研究
**English:** Encode-code-co-ac C R study studies on the encode-cocode cache of a complete isomer-a completely isomer-a completely isomer enco code-co-code-cosyt-a completely isomer enco code-co-ac C R study on the problem of ents study studies of encode-ac C problems studies of full-sa entirely isomer-a completely isomer-asal whole-sa whole isomer en enc C questions Q Re for study studies on en of en-ac C problems studies of en on full ensal complete isa completely isalalals whole iss whole isals whole ass whole ens en code en c problem Re studies on en problem of en

<a id="S011"></a>
**Original · PDF p.3:** 专业名称: 信息与通信工程
**English:** Professional name: Information and Communications Engineering Information and Communications Technology Engineering, Information and Communications Technology Engineering and Information and Communications Technology, Professional name:

<a id="S012"></a>
**Original · PDF p.3:** 研究生姓名:
**English:** P graduate student name: P graduate student name: P graduate student name: P graduate student name:

<a id="S013"></a>
**Original · PDF p.3:** 导师姓名:
**English:** Lead teacher 's name: teacher 's name: teacher 's name: teacher 's name:


<a id="pdf-page-4"></a>
## PDF page 4


<a id="pdf-page-5"></a>
## PDF page 5

<a id="S014"></a>
**Original · PDF p.5:** RESEARCH ON CODED CACHING
**English:** RESEARCH ON CODED CACHING

<a id="S015"></a>
**Original · PDF p.5:** PROBLEMS UNDER FULLY
**English:** UNDER FULLY

<a id="S016"></a>
**Original · PDF p.5:** HETEROGENEOUS
**English:** HETEROGENEOUS

<a id="S017"></a>
**Original · PDF p.5:** A Thesis Submitted to
**English:** A Thesis Submitted to

<a id="S018"></a>
**Original · PDF p.5:** Southeast University
**English:** Southeast University

<a id="S019"></a>
**Original · PDF p.5:** For the Professional Degree of Master of Electronic Information
**English:** For the Professional Degree of Electronic Information

<a id="S020"></a>
**Original · PDF p.5:** BY
**English:** BY

<a id="S021"></a>
**Original · PDF p.5:** Supervised by
**English:** Supervised by

<a id="S022"></a>
**Original · PDF p.5:** School of Information Science and Engineering
**English:** School of Information Science and Engineering

<a id="S023"></a>
**Original · PDF p.5:** Southeast University
**English:** Southeast University

<a id="S024"></a>
**Original · PDF p.5:** May 2026
**English:** May 2026


<a id="pdf-page-6"></a>
## PDF page 6


<a id="pdf-page-7"></a>
## PDF page 7

<a id="S025"></a>
**Original · PDF p.7:** 东南大学学位论文独创性声明
**English:** Initi originalist statement of the originalist statement of thesis of the South-East South University degree, University of South-East University, degree-degree thesis of the In-In-In-In A I-In A Statement of the In-In-In A Statement, a degree-ssss of the South East South University, degree-s degree in thesis of the In-In-In-In-A Statement of the In-In-In-A Statement, a asis of the In-In-In-In-A Afsis, a degree-ssss of the South-East University, University, degree-s degree, degree, a thes of thesis of the In-In-In-In-A, an in-in-in-ssss, a ac a asis, a asis, a--s, a an--s, an in,-in, an in, an in-in,,, an in

<a id="S026"></a>
**Original · PDF p.7:** 本人声明所呈交的学位论文是我个人在导师指导下进行的研究工作及取得的研究 成果。尽我所知，除了文中特别加以标注和致谢的地方外，论文中不包含其他人已经发 表或撰写过的研究成果，也不包含为获得东南大学或其它教育机构的学位或证书而使用 过的材料。与我一同工作的同志对本研究所做的任何贡献均已在论文中作了明确的说明 并表示了谢意。
**English:** To the best of my knowledge, the papers do not contain, except where they are specifically marked and appreciated, the research studies that have been published or written by others, nor the materials used to obtain degrees or certificates from South East South-East universities or other educational institutions. Any contributions made to this study by my colleagues working with me have been clearly stated in the papers and thanked.

<a id="S027"></a>
**Original · PDF p.7:** 研究生签名： 日期：
**English:** Postgraduate student signature by Postgraduate & & Ps Signed: Postgraduate Signed Date: Date: Date: Date: Date: Date: Date: Date: Date: Date: Date: Date: Date: Date: Date: Date: Date: Date: Date: Date

<a id="S028"></a>
**Original · PDF p.7:** 东南大学学位论文使用授权声明
**English:** South-East South East University degree thesississis from the South-East South East University degree thesis of the South-East University degree the use of the power-author authorization statement of authority for the use of the South-East South East University degree thesissis of the South-East South East University degree thesis of the South-East South University degree works using the power-authorized statement with an authorization statement using the use of the power-authorized statement.

<a id="S029"></a>
**Original · PDF p.7:** 东南大学、中国科学技术信息研究所、国家图书馆、《中国学术期刊（光盘版）》电 子杂志社有限公司、万方数据电子出版社、北京万方数据股份有限公司有权保留本人所 送交学位论文的复印件和电子文档，可以采用影印、缩印或其他复制手段保存论文。本 人电子文档的内容和纸质论文的内容相一致。除在保密期内的保密论文外，允许论文被 查阅和借阅，可以公布（包括以电子信息形式刊登）论文的全部内容或中、英文摘要等 部分内容。论文的公布（包括以电子信息形式刊登）授权东南大学研究生院办理。
**English:** The South-East University, the China Institute for Science and Technology Information, the National Library, the National Library, the Chinese Academic Journal (CD-CD-ROM version) Electric and Electronic Journals Ltd., the Wenfon Electronic Data Press, the Wen parties' Data Electronic Publishing Press and the All-China Data Company of Beijing, China All-China Data Company, Ltd., are entitled to retain copies of and electronic files of the papers delivered by them, and to keep the papers by means of photocopying, thumb print-tamp, or other reproduction. The contents of the electronic person's electronic files are consistent with the contents of paper papers. In addition to confidential papers held during the confidential period, the papers are allowed to be consulted and borrowed, the papers are published in full or in Chinese and English abstracts, and are published in all or in part of the papers (including electronic information) and are published.

<a id="S030"></a>
**Original · PDF p.7:** 研究生签名： 导师签名： 日期：
**English:** Postgraduate student signature by Postgraduate & Ps & Ps & Ps Signed: Pss Ps & Ps Signed by Presenter Signed & Signed & & Signed & Signed & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & & TY & & TY & _ & _ & TY Signed &


<a id="pdf-page-8"></a>
## PDF page 8


<a id="pdf-page-9"></a>
## PDF page 9

<a id="S031"></a>
**Original · PDF p.9:** 摘　要
**English:** Abstract

<a id="S032"></a>
**Original · PDF p.9:** 随着移动通信与互联网技术的飞速发展，全球网络流量持续快速增长。受用户作息 规律的影响，网络流量呈现出典型的峰谷周期性特征，高峰时段的网络拥塞问题日益突 出。编码缓存技术通过在网络空闲时段（放置阶段）将内容预先存储至用户本地缓存， 在高峰时段（传输阶段）利用编码多播同时满足多个用户的请求，从而有效降低网络传 输负载。传统编码缓存研究多集中于同构场景，即所有文件大小相等且用户缓存容量相 等。然而，实际网络中文件大小与用户缓存容量存在显著差异，研究完全异构编码缓存 问题具有重要的理论与应用价值。 本文针对两个具体场景（N = 3，K = 2 与N = 2，K = 2）展开研究，其中N 为 文件数，K 为用户数，采用基于熵空间与香农型不等式的计算机辅助研究方法。该方法 将编码缓存问题的所有可行方案刻画为满足一组线性约束的解集，并通过面点转换求出 其中所有基本方案——每个基本方案对应一组文件大小、用户缓存容量与各请求组合下 的最优传输速率的具体取值，任意可行的编码缓存方案均可由这些基本方案线性组合表 示。因此，求解全部基本方案即等价于完整刻画文件大小、缓存容量与传输速率之间的 最优权衡关系。 首先，本文针对N = 3 文件K = 2 用户完全异构的编码缓存模型展开研究。本文 推导了描述系统约束的紧致不等式组，随后利用对偶描述法与Benson 算法进行面点转 换，求解出该问题对应的全部60 个基本方案，并给出了每个基本方案的显式编码构造。 通过将现有通用编码方案实例化至该具体场景，并与本文针对该场景所构造的方案进行 对比，结果表明本文方案在峰值传输速率、平均传输速率及考虑文件流行度的期望传输 速率三个维度上均优于现有通用方案在该场景下的实例化表现。 其次，本文针对N = 2 文件K = 2 用户完全异构的安全性编码缓存模型展开研究。 在传统模型基础上引入信息论安全约束，要求每个用户不能从本地缓存与传输信号中 获取任何其未申请文件的内容。本文沿用相同的计算机辅助研究框架，求解出该问题对 应的3 个基本方案，并给出了每个基本方案满足确定性解码与安全性的显式编码构造。 设两个文件的大小分别为F1 与F2，两个用户的缓存容量分别为M1 与M2，进一步推 导出该模型的平均传输速率为Raver = 1
**English:** As mobile communications and Internet technologies develop rapidly, global network traffic continues to grow. User routines give network traffic a pronounced periodic peak-valley pattern, making congestion during peak periods increasingly severe. Coded caching pre-stores content in users' local caches during off-peak (placement) periods and uses coded multicasting during peak (delivery) periods to serve multiple requests simultaneously, reducing transmission load. Existing coded-caching research mainly considers homogeneous settings, where all files have the same size and all users have the same cache capacity. Real networks are heterogeneous in both file sizes and cache capacities, so fully heterogeneous coded caching has important theoretical and practical value. This thesis studies two scenarios, N = 3, K = 2 and N = 2, K = 2, where N is the number of files and K is the number of users, using a computer-aided method based on the entropy space and Shannon-type inequalities. The method represents all feasible coded-caching schemes as solutions to a set of linear constraints and obtains all basic schemes through H-to-V representation conversion. Each basic scheme specifies file sizes, user cache capacities and optimal transmission rates for all request combinations. Every feasible scheme is a linear combination of these basic schemes; finding all basic schemes therefore gives the complete optimal trade-off among file size, cache capacity and transmission rate.

<a id="S033"></a>
**Original · PDF p.9:** 4(3 max{F1, F2} + min{F1, F2})，峰值传输速率为
**English:** The average transmission rate is Raver = 1/4 (3 max{F1, F2} + min{F1, F2}), and the peak transmission rate is

<a id="S034"></a>
**Original · PDF p.9:** Rworst = max{F1, F2}，并证明了保证安全性的最优解必须满足两个用户的缓存容量相等， 即M1 = M2。 本文的研究表明，基于计算机辅助的多面体面点转换方法能够有效求解小规模编码 缓存问题的精确容量区域，所得基本方案为构造一般情况下的编码方案提供了系统化的 理论框架，所得结论在付费流媒体等对内容安全性有要求的实际场景中具有一定的工程 应用价值。
**English:** Rworst = max{F1, F2}. It is further proved that an optimal secure solution must give the two users equal cache capacities, namely M1 = M2. Overall, this work shows that computer-aided polyhedral H-to-V conversion can solve exact capacity regions for small fully heterogeneous coded-caching problems. The resulting basic schemes provide a systematic framework for constructing schemes in general settings, and the conclusions have engineering value for applications such as paid streaming services where content security is required.


<a id="pdf-page-10"></a>
## PDF page 10

<a id="S035"></a>
**Original · PDF p.10:** 关键词：编码缓存；异构网络；安全性；计算机辅助；多面体方法
**English:** Keywords: Encode cache: code cache: code cache; isiths network; isiths network; isiths network; iso-iths network; security; security; computer-aided; computer-aided; computer aids; polyhedids method for polyh faceacethids; polythyids; polythids (plosidals) method methods; polythids method methods ( polyhids) method methods ( polyids) keywords: keyword keywords: code cache: code cache; code cache; issi network; issi network; issi network; isi network; iso network; safety; security; security; computer security; computer-aided computer support; computer aids; polythidals polycoalalalalss ( polythidalsco polydxalss ( polycoalalal poly polydscoals method keyword keywords keyword code;


<a id="pdf-page-11"></a>
## PDF page 11

<a id="H001"></a>
### Abstract
**English:** Abstract

<a id="S036"></a>
**Original · PDF p.11:** With the rapid development of mobile communication and Internet technologies, global network traffic has been growing continuously. Due to users’ daily routines, network traffic exhibits typical peak-valley periodic characteristics, making congestion during peak hours an increasingly prominent problem. Coded caching technology addresses this issue by pre-storing content in users’ local caches during off-peak periods (placement phase), and leveraging coded multicasting to simultaneously serve multiple user requests during peak hours (delivery phase), thereby effectively reducing network transmission load. Traditional coded caching research has largely focused on homogeneous settings, where all file sizes are equal and all user cache capacities are identical. However, in practical networks, file sizes and user cache capacities vary significantly, making the study of fully heterogeneous coded caching problems of considerable theoretical and practical value. This paper investigates two specific scenarios (N = 3, K = 2 and N = 2, K = 2), where N denotes the number of files and K denotes the number of users. A computer-aided approach based on the entropy space and Shannon-type inequalities is adopted. This approach character- izes all feasible coded caching schemes as a solution set satisfying a set of linear constraints, and obtains all basic schemes therein via H-to-V representation conversion —each basic scheme corresponds to a specific combination of file sizes, cache capacities, and optimal transmission rates for each request pattern, and any feasible coded caching scheme can be expressed as a non- negative linear combination of these basic schemes. Therefore, solving for all basic schemes is equivalent to completely characterizing the optimal trade-off among file sizes, cache capacities, and transmission rates. First, this paper investigates the fully heterogeneous coded caching model with N = 3 files and K = 2 users. A tight set of linear inequalities describing the system constraints is derived, and H-to-V representation conversion is then performed using the double description method and Benson’s algorithm, yielding all 60 basic schemes, with an explicit coding con- struction provided for each. By instantiating existing general-purpose coded caching schemes to this specific scenario and comparing them with the schemes constructed in this paper, it is shown that the proposed schemes outperform the instantiated existing schemes in terms of peak transmission rate, average transmission rate, and expected transmission rate weighted by file popularity. Second, this paper investigates the fully heterogeneous secure coded caching model with N = 2 files and K = 2 users. An information-theoretic security constraint is introduced
**English:** With the rapid development of mobile communication and Internet technologies, global network traffic has been growing continuously. Due to users’ daily routines, network traffic exhibits typical peak-valley periodic characteristics, making congestion during peak hours an increasingly prominent problem. Coded caching technology addresses this issue by pre-storing content in users’ local caches during off-peak periods (placement phase), and leveraging coded multicasting to simultaneously serve multiple user requests during peak hours (delivery phase), thereby effectively reducing network transmission load. Traditional coded caching research has largely focused on homogeneous settings, where all file sizes are equal and all user cache capacities are identical. However, in practical networks, file sizes and user cache capacities vary significantly, making the study of fully heterogeneous coded caching problems of considerable theoretical and practical value. This paper investigates two specific scenarios (N = 3, K = 2 and N = 2, K = 2), where N denotes the number of files and K denotes the number of users. A computer-aided approach based on the entropy space and Shannon-type inequalities is adopted. This approach character- izes all feasible coded caching schemes as a solution set satisfying a set of linear constraints, and obtains all basic schemes therein via H-to-V representation conversion —each basic scheme corresponds to a specific combination of file sizes, cache capacities, and optimal transmission rates for each request pattern, and any feasible coded caching scheme can be expressed as a non- negative linear combination of these basic schemes. Therefore, solving for all basic schemes is equivalent to completely characterizing the optimal trade-off among file sizes, cache capacities, and transmission rates. First, this paper investigates the fully heterogeneous coded caching model with N = 3 files and K = 2 users. A tight set of linear inequalities describing the system constraints is derived, and H-to-V representation conversion is then performed using the double description method and Benson’s algorithm, yielding all 60 basic schemes, with an explicit coding con- struction provided for each. By instantiating existing general-purpose coded caching schemes to this specific scenario and comparing them with the schemes constructed in this paper, it is shown that the proposed schemes outperform the instantiated existing schemes in terms of peak transmission rate, average transmission rate, and expected transmission rate weighted by file popularity. Second, this paper investigates the fully heterogeneous secure coded caching model with N = 2 files and K = 2 users. An information-theoretic security constraint is introduced


<a id="pdf-page-12"></a>
## PDF page 12

<a id="S037"></a>
**Original · PDF p.12:** on top of the traditional model, requiring that each user cannot obtain any information about files it did not request from either its local cache or the transmitted signals. Using the same computer-aided framework, all 3 basic schemes are derived, with an explicit coding construction satisfying correct decoding and security provided for each. Denoting the sizes of the two files as F1 and F2, and the cache capacities of the two users as M1 and M2, the average transmission rate is derived as Raver = 1
**English:** on top of the traditional model, requiring that each user cannot obtain any information about files it did not request from either its local cache or the transmitted signals. Using the same computer-aided framework, all 3 basic schemes are derived, with an explicit coding construction satisfying correct decoding and security provided for each. Denoting the sizes of the two files as F1 and F2, and the cache capacities of the two users as M1 and M2, the average transmission rate is derived as Raver = 1

<a id="S038"></a>
**Original · PDF p.12:** 4(3 max{F1, F2} + min{F1, F2}) and the peak transmission rate as
**English:** 4(3 max{F1, F2} + min{F1, F2}) and the peak transmission rate as

<a id="S039"></a>
**Original · PDF p.12:** Rworst = max{F1, F2}. It is further proved that the optimal solution guaranteeing security must satisfy equal cache capacities for both users, i.e., M1 = M2. The results of this paper demonstrate that the computer-aided polyhedral H-to-V represen- tation conversion method can effectively characterize the exact capacity region of small-scale coded caching problems. The derived basic schemes provide a systematic theoretical frame- work for constructing coding schemes in general settings, and the conclusions hold practical engineering value in scenarios with content security requirements, such as paid streaming me- dia services.
**English:** Rworst = max{F1, F2}. It is further proved that the optimal solution guaranteeing security must satisfy equal cache capacities for both users, i.e., M1 = M2. The results of this paper demonstrate that the computer-aided polyhedral H-to-V represen- tation conversion method can effectively characterize the exact capacity region of small-scale coded caching problems. The derived basic schemes provide a systematic theoretical frame- work for constructing coding schemes in general settings, and the conclusions hold practical engineering value in scenarios with content security requirements, such as paid streaming me- dia services.

<a id="S040"></a>
**Original · PDF p.12:** Keywords: Coded Caching; Heterogeneous Network; Security; Computer-Aided; Polyhedral Method
**English:** Keywords: Coded Caching; Heterogeneous Network; Security; Computer-Aided; Polyhedral


<a id="pdf-page-13"></a>
## PDF page 13

<a id="S041"></a>
**Original · PDF p.13:** 目　录
**English:** CONTENTS

<a id="S042"></a>
**Original · PDF p.13:** 摘　　要. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . I
**English:** 摘 要. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . I

<a id="S043"></a>
**Original · PDF p.13:** Abstract . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . III
**English:** Abstract . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . III

<a id="S044"></a>
**Original · PDF p.13:** 目　　录. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . V
**English:** 目 录. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . V

<a id="S045"></a>
**Original · PDF p.13:** 插图目录. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . VII
**English:** 插图目录. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . VII

<a id="S046"></a>
**Original · PDF p.13:** 表格目录. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . IX
**English:** 表格目录. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . IX

<a id="S047"></a>
**Original · PDF p.13:** 算法目录. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . XI
**English:** 算法目录. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . XI

<a id="S048"></a>
**Original · PDF p.13:** 第一章 绪论. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1 1.1 研究背景. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1 1.2 国内外研究现状. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2 1.3 本文的主要工作. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6 1.4 论文组织结构 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
**English:** 第一章 绪论. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1.1 研究背景. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1.2 国内外研究现状. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2 1.3 本文的主要工作. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6 1.4 论文组织结构 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7

<a id="H002"></a>
### 第二章 编码缓存问题的基础理论. . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
**English:** Chapter 2 Basic theory of coded caching............................9

<a id="S049"></a>
**Original · PDF p.13:** 2.1 引言. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
**English:** 2.1 引言. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9

<a id="H003"></a>
### 2.2 编码缓存问题的基本模型. . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
**English:** 2.2 Basic model of coded caching. . . . . . . . . . . . . . . . . . . . . . . . . . . . 9

<a id="H004"></a>
### 2.3 编码缓存问题的一般化研究方法. . . . . . . . . . . . . . . . . . . . . . . . 11
**English:** 2.3 General methods for coded caching. . . . . . . . . . . . . . . . . . . . . . . . 11

<a id="H005"></a>
### 2.3.1 Maddah-Ali 与Niesen 的编码方案与重要结论 . . . . . . . . . . . . 11
**English:** 2.3.1 The coding options and important conclusions of -Ali and Niesen......................................................................................................................................................................................................................................................................................................................................................

<a id="H006"></a>
### 2.3.2 Yu 的编码方案与重要结论. . . . . . . . . . . . . . . . . . . . . . . 13
**English:** 2.3.2 Yu's coding program and major conclusions.............................................................................................................................................................................................................................................................................................................................................................................................................................................................. 13

<a id="H007"></a>
### 2.4 基于计算机辅助的编码缓存问题的研究方法. . . . . . . . . . . . . . . . . 15
**English:** 2.4 基于计算机辅助的编码缓存问题的Research methods. . . . . . . . . . . . . . . . . 15

<a id="H008"></a>
### 2.5 完全异构下的编码缓存——两文件两用户情形的精确容量. . . . . . . . . 17
**English:** 2.5 完全异构下的编码缓存——two files and two users情形的精确容量. . . . . . . . . 17

<a id="H009"></a>
### 2.5.1 将多请求模式下的速率权衡问题转化为多面体刻画问题. . . . . . 17
**English:** 2.5.1 Conversion of the rate-weighting issue under the multi-request model mode from the rate-weighting issue under the multi-request model into a polyc face carcsing problem ... 17 ... ... ...

<a id="S050"></a>
**Original · PDF p.13:** 2.5.2 线性不等式导出. . . . . . . . . . . . . . . . . . . . . . . . . . . . . 18
**English:** 2.5.2 Linear export of linear variations and variations ... ................................................................................................................................................................................................ 18... 18... 18

<a id="H010"></a>
### 2.5.3 利用基本方案构造性可达证明. . . . . . . . . . . . . . . . . . . . . 20
**English:** 2.5.3 利用基本方案构造性可达Proof. . . . . . . . . . . . . . . . . . . . . 20

<a id="S051"></a>
**Original · PDF p.13:** 2.6 面点转换算法 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21 2.6.1 对偶描述法 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21 2.6.2 Benson 算法. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 24
**English:** 2.6 面点转换算法 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21 2.6.1 对偶描述法 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21 2.6.2 Benson 算法. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 24

<a id="H011"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究. . . . . . . . . . . . . . . . 27
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting


<a id="pdf-page-14"></a>
## PDF page 14

<a id="S052"></a>
**Original · PDF p.14:** 3.1 引言. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 27 3.2 系统模型. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 28
**English:** 3.1 引言. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 27 3.2 系统模型. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 28

<a id="H012"></a>
### 3.3 用于描述三文件两用户模型的多面锥体的紧致不等式. . . . . . . . . . . . 30
**English:** 3.3 用于描述three files and two users模型的多面锥体的紧致不等式. . . . . . . . . . . . 30

<a id="H013"></a>
### 3.3.1 去对称后的不等式组. . . . . . . . . . . . . . . . . . . . . . . . . . 30
**English:** 3.33.1 Go to the sysymmet after the syms of the different groups... ... ... ... ....................................................................................................................................... 30... 30... 30... 30... 30... 30... 30 ... 30 ... 30 ... 30 ... 30 ... 30 ... 30 ... 30 ... 30 ... ... 30 ... ... ... 30 ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ...

<a id="H014"></a>
### 3.3.2 编码缓存问题的对称性及其应用 . . . . . . . . . . . . . . . . . . . 36
**English:** 3.33.2 The sysyms and their applications for encoded caching problems... .......................................................................................................................... 36, 36, 36, 36, 36, 36, 36, 36, 36, 36, 36.................................................................................................................................................................................................................36.36....36.36....36.36....36....36.36.36....36.36....36.36.36.36.36.36.36.36.36....36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36.36 ....36 ....36.36 ....36.36 ....36

<a id="H015"></a>
### 3.4 用于描述三文件两用户模型的多面锥体的生成元 . . . . . . . . . . . . . . 37
**English:** 3.4 用于描述three files and two users模型的多面锥体的Generators . . . . . . . . . . . . . . 37

<a id="S053"></a>
**Original · PDF p.14:** 3.5 对比分析. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 44 3.6 本章小结. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 48 3.A 逆定理证明. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 49
**English:** 3.5 对比分析. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 44 3.6 本章小结. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 48 3.A 逆定理证明. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 49

<a id="H016"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究. . . . . . . . . . . . 77
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="S054"></a>
**Original · PDF p.14:** 4.1 引言. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 77 4.2 系统模型. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 78 4.3 主要结论. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 79
**English:** 4.1 引言. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 77 4.2 系统模型. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 78 4.3 主要结论. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 79

<a id="H017"></a>
### 4.4 当N = K = 2 时安全性问题的可达性证明. . . . . . . . . . . . . . . . . . 81
**English:** 4.4 当N = K = 2 时安全性问题的Achievability proof. . . . . . . . . . . . . . . . . . 81

<a id="H018"></a>
### 4.5 当N = K = 2 时安全性问题的逆定理证明. . . . . . . . . . . . . . . . . . 95
**English:** 4.5 当N = K = 2 时安全性问题的Converse proof. . . . . . . . . . . . . . . . . . 95

<a id="S055"></a>
**Original · PDF p.14:** 4.6 本章小结. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 103
**English:** 4.6 本章小结. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 103

<a id="S056"></a>
**Original · PDF p.14:** 第五章 总结与展望. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 105 5.1 总结. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 105 5.2 展望. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 105
**English:** 第五章 总结与展望. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 105 5.1 总结. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 105 5.2 展望. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 105

<a id="S057"></a>
**Original · PDF p.14:** 附录A 利用对称性扩展紧致不等式 . . . . . . . . . . . . . . . . . . . . . . . . . . 107
**English:** Appendix A to appendix A uses symm symmmetry to extend in a very tight and very varied manners ... ................................................................................................................................................... 107... 107...... ... ... ... ... ... ... ... ...................................................................................................................................................... ............... .................................................................................................................................................................................................................. ... ............................................................................................................

<a id="S058"></a>
**Original · PDF p.14:** 参考文献. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 137
**English:** 参考文献. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 137


<a id="pdf-page-15"></a>
## PDF page 15

<a id="S059"></a>
**Original · PDF p.15:** 插图目录
**English:** The IX para to the I para to the directory of the selected table of the thesssssss the thets the thesssssss the thesssss the thessssss the thesssssss the thessssss the directory the

<a id="S060"></a>
**Original · PDF p.15:** 2-1 模型示意图. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 10
**English:** 2-1 模型示意图. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 10

<a id="S061"></a>
**Original · PDF p.15:** 3-1 N = 3 个文件和K = 2 个用户的异构编码缓存系统. . . . . . . . . . . . . 28
**English:** 3-1 3- files and K = K = the hesi-siths code-coded cache system for 2 users.............................................................................................................. 28...... 28...... 28......................................................................................................... ...... 28... ...... ...... ... ... ... ... ... ... ... ... ... 28 ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... ... 3 1 ... 3 1 Z

<a id="S062"></a>
**Original · PDF p.15:** 4-1 N = 2 个文件和K = 2 个用户的异构编码缓存系统. . . . . . . . . . . . . 78
**English:** 4-1 files 4-1 files and K = K = the hethi-coded buffer system for 2 users............................................................................................................................787878787878... ...... ........................................................................................................................... ............. ................................................................................................................


<a id="pdf-page-16"></a>
## PDF page 16


<a id="pdf-page-17"></a>
## PDF page 17

<a id="S063"></a>
**Original · PDF p.17:** 表格目录
**English:** Table

<a id="S064"></a>
**Original · PDF p.17:** 3.1 生成元 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 37 3.2 生成元（去对称化） . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 39
**English:** 3.1 生成元 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 37 3.2 生成元（去对称化） . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 39


<a id="pdf-page-18"></a>
## PDF page 18


<a id="pdf-page-19"></a>
## PDF page 19

<a id="H019"></a>
### 算法目录
**English:** List of Algorithms

<a id="S065"></a>
**Original · PDF p.19:** 2.1 编码缓存方案 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
**English:** 2.1 编码缓存方案 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12


<a id="pdf-page-20"></a>
## PDF page 20


<a id="pdf-page-21"></a>
## PDF page 21

<a id="H020"></a>
### 第一章绪论
**English:** Chapter 1 Introduction

<a id="H021"></a>
### 1.1 研究背景
**English:** 1.1 Research background

<a id="S066"></a>
**Original · PDF p.21:** 最近几十年，移动通信与互联网技术飞速发展，从3G 时代以网页浏览和图像分享 为主的窄带网络连接，到4G 时代社交媒体和移动视频等领域开始全面普及宽带体验， 再到现今的5G 时代带来的工业互联网、超高清视频实时直播以及云游戏等新应用[1]。 网络能力已经从最初的人人互联时代发展到了万物互联时代。伴随着网络的飞速发展， 现今的网络主流业务也已经逐渐发展为增强现实(AR)、虚拟现实(VR)、自动驾驶以及 分布式训练大模型等多网络性能有着极苛刻要求的项目，这些均对网络技术的持续优化 提出了更高要求[2]。在这个发展过程中诞生了许多新兴技术：例如利用时分双工工作模 式下带来的信道互易性实现的大规模多输入多输出[3] 技术、利用LED 或激光二极管发 出的可见光边照明边实现超高速、高安全的无线数据传输的可见光通信技术[4]，然而这 些新兴技术主要聚焦于物理层优化。 与此同时值得关注的是网络负载呈现出典型的“白天高、晚上低”的周期性规律， 这一现象主要由人类社会的作息习惯驱动[5]。在工作日的日间时段（上午9 点至下午
**English:** The new applications have developed rapidly in recent decades, with mobile communications and Internet technology expanding rapidly, and new applications such as the new application , which has developed from the early days of human interconnection to the age of the whole. With the rapid growth of the network, the mainstream operation of the current network has evolved into a much demanding project for enhancing the multi-network performance of multiple capabilities such as reality (AR), virtual reality (VR), auto-dri drive and distributed modeling, which are extremely demanding, such as the social media and mobile video, which are now the 5G era, industrial Internet, ultra-high-high-resolution video live and cloud games, which have created a new application of . In this development, many new technologies have emerged: for example, the massive multi-in-man-to-man-to-man-to-man-to-man-to-man-to-man-man-to-man-man-to-man-to-man-man-man-to-man-to-man-to-day-man-to-day-to-to-to-to-day- Days during the day-s day on the working day during the day of working day working hours (9 a.m. 9 a.m. from 9 a.m. to 9 a.m. from 9 a.m. to noon p.m. noon p.m. to noon p.m. noon during the day of work day during the day of working hours during the day of working day during the day of working hours during the day of working day during working day working hours during working days during working hours (9 p. 9 a. p. hours 9 a. p. noon p. noon p. noon p. noon p. noon p. noon p. noon p. noon p. noon p. 9 p. noon p. noon p. noon p. noon p. noon during hours during day during working hours working

<a id="H022"></a>
### 6 点），随着大量用户进入办公、教育或商业场所，固定宽带和蜂窝网络会迎来高峰需
**English:** As large numbers of users enter office, educational or commercial premises, fixed broadband and cell-bong networks will reach peak demand demands as a large number of users enter office, educational or commercial premises, fixed broadband and cell-cell network fixed broadband and cellular networks will reach peak demand peaks as large numbers of users enter office, educational or commercial premises.

<a id="S067"></a>
**Original · PDF p.21:** 求——视频会议、在线协作、云端数据读写以及各类业务系统的访问构成了主要流量来 源[6]。到了晚间，随着人群返回居住地，家庭场景中的流媒体娱乐（如4K 视频、云游 戏）会形成另一波高峰，从全网总吞吐量的宏观视角来看，深夜至凌晨时段（通常为凌 晨0 点至6 点）的网络负载会显著下降，进入所谓的“波谷期”。这种昼夜节律对网络 规划[7] 具有重要意义：运营商不仅可以在夜间的低负载窗口进行核心网设备的升级割 接[8]，还可以利用波谷时期的空闲带宽和计算资源，预先将热门内容推送至边缘节点或 用户终端进行缓存(Caching)，从而在流量高峰时段优先从本地的缓存中获取内容，规 避网络传输，可显著缓解通信网络的传输压力，优化用户体验。这种缓存技术充分利用 闲时通信资源，合理设计缓存内容，从而实现负载均衡[9]。 传统非编码缓存方案所能利用的增益仅限于本地缓存增益，即用户直接从本地缓存 中读取所需内容，从而减少对共享链路的传输需求。然而，服务器通过共享广播链路发 送内容时，每次传输仅能满足单一用户的需求，即便多个用户同时在线，服务器也无法 通过一次广播同时满足不同用户各自所需的内容。为此，Maddah-Ali 与Niesen 引入编 码技术，通过协同规划缓存内容的预先布置与实时传输策略，在交付时为多个用户生成 可同时受益的编码组播信号，从而额外获得全局缓存增益，在不增加用户间协作的前提 下实现了随用户数量线性增长的速率降低。 2014 年，Maddah-Ali 与Niesen 发表了编码缓存领域的奠基性文献[10]，提出将系统
**English:** By evening, as people return to their places of residence, the stream media entertainment in the home setting (such as 4K videos, cloud games) will form another wave peak, from the macro perspective of total Internet-wide throughput through the Internet, and from the full net-wide bandwidth macro view of late night to early dawn hours (usually 0-6 amortam 0-6 points), the network loads of the night-night to early dawn hours (usually 0-6 points in the morning 0-6 points in the morning) will decline significantly from the night-night to the early morning hours segment (the usual number of 0-6 points in the morning) to the so-called “wave valley” period. The day-and-night season is important for the network to plan -based storage time, not only to upgrade the core network equipment at the low-loading window of the night-time, but to significantly reduce the pressure for communication network, using the air band and computing resources during the valley period, to reduce the need for local communications by using the non-use-to-use-to-use-to-use-to-use-to-to-to-to-t- However, when sending content, the server shares the broadcast links to share broadcast links, sending the content, each transfer can only meet the needs of a single user only by sending it to a single user, and even if multiple users are simultaneously online, the server cannot meet the content of the different users by broadcasting one broadcast at the same time. To this end, -Ali and Niesen introduced compilation technology, which generated a simultaneously beneficial coding grouping signal for multiple users at delivery by sy-jointly planning pre-positioning and real-time transmission strategies for cache content caches, generating a simultaneously beneficial coding group signal for multiple users at delivery, thereby generating an additional global cache gain, resulting in a reduction in the rate of linear growth of the user numbers along with the user, without increasing collaboration among users, without increasing collaboration among users. 2014: -Ali and Niesen published the core documentation in the code cache field , which proposes to bring the system to a global cache, and to reduce the rate of linear growth with the user-to-to-user at a reduced rate of linear growth with less linear growth without increasing collaboration among users without increasing collaboration


<a id="pdf-page-22"></a>
## PDF page 22

<a id="S068"></a>
**Original · PDF p.22:** 运行划分为放置阶段与传输阶段：在流量低峰期预先将内容存入用户本地缓存，在流量 高峰期通过编码组播信号同时满足多个用户的请求，从而在本地缓存增益之外额外获得 全局缓存增益，有效缓解了网络瓶颈问题。这一框架揭示了缓存容量与传输速率之间的 内在权衡关系——缓存容量越大，传输阶段所需发送的信息量越少，如何在两者之间寻 求最优权衡，构成了编码缓存理论研究的核心问题之一。 编码缓存技术已被广泛研究于多种实际网络架构中，包括蜂窝网络中基站与用户设 备的协同缓存、内容分发网络（CDN）中的边缘节点预缓存，以及设备到设备（D2D） 通信中的去中心化缓存等场景[11,12]，展现出广泛的应用前景。尽管编码缓存的理论框架 已相对成熟，但在一般参数条件下确定最优存储-速率权衡仍面临计算复杂度随规模指 数增长的挑战[13]，使其成为信息论与通信领域长期关注的开放性问题之一。本文正是 针对这一挑战，以小规模完全异构场景为切入点，借助计算机辅助研究方法精确刻画最 优存储-速率权衡，尝试从具体场景中归纳规律，为更大规模问题的求解提供理论依据。
**English:** The framework reveals the inherent trade-off between the buffer capacity and transmission rates — the larger the capacity of the buffer capacity, the less information that is sent at the transmission stage, the less information that is sent at the transmission stage, the better balance between the lower traffic peak, the best of the information needed in the delivery phase, one of the core issues in theoretical research on the code buffer theory. The code buffer technology has been extensively studied in a variety of practical network structures, including the co-bing station-in-bing station-in-bing-bing-bing-bing-breaaaxiable storage in the cell-bing network (CDN), the marginal storage of the edges in the content distribution network (CDN) and the decentralized buffer of equipment to equipment (D2D) communications – the search for the best balance between the best and best applications presented as one of the most pressing areas of interest in the theory X1 and the most powerful areas of interest in the technology.

<a id="H023"></a>
### 1.2 国内外研究现状
**English:** 1.2 Research status

<a id="S069"></a>
**Original · PDF p.22:** Maddah-Ali 与Niesen 首次将编码与缓存相结合，提出信息论框架下的编码缓存系 统模型[10]。在编码缓存系统中，传输速率与用户请求的文件密切相关：对于一个包含N 个文件、K 个用户的系统，共有N K 种不同的请求组合，每种组合对应一个传输速率， 从而构成一个规模庞大的多目标优化问题。理想的优化目标是同时降低所有请求组合对 应的传输速率，但这在实践中极具挑战性。为此，Maddah-Ali 与Niesen 将优化目标转向 峰值传输速率——即所有可能请求组合中所需传输速率的最大值，以刻画系统在最坏情 形下的传输负担。在此基础上，最优峰值传输速率定义为在给定缓存容量约束下，通过 优化缓存放置与传输方案所能实现的峰值传输速率的最小值，本质上构成一个最小-最 大（minimax）优化问题，这一转化将多目标优化问题统一为单一标量指标的优化，使 问题具备了可分析的理论结构，并自然引出了缓存容量与最优峰值传输速率之间的权衡 关系，即编码缓存问题中的存储-速率权衡。Maddah-Ali 与Niesen 提出了一种基于非编 码放置与编码传输的方案（以下简称MAN 方案），从理论上证明该方案相较于传统非 编码方案存在 1 1+KM/N 的全局增益（其中M 为用户本地缓存容量），表明该增益取决 于所有用户本地缓存容量总和与文件数之比。同时，Maddah-Ali 与Niesen 利用割集界 （一种基于信息论推导的传输速率下界）推导了问题的理论下界，证明所提方案的乘法 间隙（即可达峰值传输速率与最优峰值传输速率之比）不超过12 倍，并给出了N = 2 文件K = 2 用户场景下的最优峰值传输速率；然而其余场景下的问题仍然是开放性的。 基于上述编码缓存基础模型，后续研究主要沿以下几条线索展开：其一，针对编码 方案本身的构造与优化，研究者在不同参数场景下提出了改进方案，逐步压缩可达速率 与理论下界之间的乘法间隙；其二，研究者不断推导更紧致的信息论下界，为最优性证 明提供理论支撑；其三，部分研究者借助计算机辅助研究方法，对小规模场景展开精确 分析，尝试从特殊情形中归纳规律，以期为通用解法提供理论依据；其四，针对付费内
**English:** The desired optimal goal is to simultaneously reduce the transmission rate of all the requested combinations to the required transmission rate for all requests, but in practice it is extremely challenging. To this end, -Ali and Niesen will optimize target to peak transmission rate, which is the smallest-most-highest, and the most important (mimax) optimal (mimax) and the biggest (mimax) optimalized rate of transmission to capture the transmission burden of the system in the worst-w worst-case scenario. On this basis, the most-highest-high-high-high-high-high-high-high-high-high-high-highest (mimax) optimization of the transmission burden of the system in the worst-case scenario. The optimal transmission rate is defined as the single-string and averaged-high-high-high-string ratio, which is the single-string-and-highest-highest-highest-highest-high-lowest-lowest-dense, which is the single-string-and-string-high-high-high-dift-d; the single-ding-dif- , -Ali and Niesen proposed a programme based on non-compal code placement and code transfer (hereinafter MAN) that theoretically demonstrates that the programme is comparable to the traditional non-coded programme, with a global gain of 1+KM/N (M is the user’s local crec local capacity), indicating that the increase is dependent on the sum of local cakeage capacity of all users and the number of documents. , -Ali and Niesen proposed a programme based on non-compix-coding placement and coding (hereinafter referred to as the Man-MAN programme), which in theory that the programme’s lower theoretical boundaries are compared to the traditional non-coded programme (where M is the user’s local crectage capacity), which shows that the overall gain is based on the total local creath capacity of all users. The -Ali and Niesen proposed a more open-down scenario based on the above-mentioned code-draw-down of the underlying theoretical advantage, which provides a more powerful-down-down-down-down-down-down-down-down-down-down


<a id="pdf-page-23"></a>
## PDF page 23

<a id="H024"></a>
### 第一章 绪论
**English:** Chapter 1 Introduction

<a id="S070"></a>
**Original · PDF p.23:** 容等有安全性需求的实际场景，研究者在模型中引入安全性约束，探索满足信息论安全 性的编码缓存方案。本节将沿上述脉络介绍各方向的代表性工作。 就编码方案的构造与优化而言，Yu 等人发现，在文献[10] 给出的编码方案中，传输 阶段存在冗余[14]。通过引入” 请求类型” 这一精细化分析工具，Yu 等人将所有可能的用 户请求组合按结构特征划分为不同类别，并为每一类请求分别推导出紧致的速率下界， 从而将最优存储-速率权衡的乘法间隙在特定参数范围内从常数倍压缩至精确最优，即 可达速率与理论下界在该范围内完全吻合。相较于Maddah-Ali 与Niesen 仅分析最优峰 值传输速率，Yu 等人将性能指标的研究扩展至平均传输速率，使得推导出的结论不仅 能刻画峰值传输速率，还能刻画文件流行度（即各文件被请求的概率分布）为均匀分布 下的期望表现，更贴近实际系统的性能评估。此外，Yu 等人将适用场景从中心化系统 扩展至去中心化系统，证明了用户无需协调、独立填充缓存时，仍可精确刻画速率与缓 存容量之间的权衡关系，揭示了在非编码放置下，最优放置方案具有普适性[14]——即同 一放置方案能够同时对所有类型的请求达到最优。 与Yu 等人和MAN 方案所构建的非编码放置与编码传输方案不同，Chen 等人首次 在放置阶段与传输阶段同时引入编码技术[15]，提出了一种双阶段协同编码策略。针对用 户缓存容量较小且用户数不少于文件数（K ≥N）的场景，Chen 等人证明所提方案的 可达速率能够精确达到割集界，在该场景下实现了严格意义上的最优性，且峰值传输速 率严格优于MAN 方案[10]。这一结论不仅为小缓存场景下的系统设计提供了最优方案， 更揭示了在放置阶段引入编码的必要性——单纯依赖非编码放置的MAN 方案在该场景 下无法达到最优。 对于放置阶段和传输阶段编码方案的进一步优化，研究者们从不同的系统规模与 参数取值出发展开了深入研究。Wan 等人专门针对用户数大于文件数（K > N）的场 景[16]，沿用MAN 方案的非编码放置策略，提出了新的传输编码方案，充分利用多用户 可能请求相同文件所产生的组播机会，并证明了该方案在N = 2 的场景下于非编码放 置框架内具有最优性，同时在一般场景下峰值传输速率严格低于现有方案。Sahraei 与 Gastpar 针对N = 2 文件K 用户的场景[17] 提出了新的编码方案，该方案在放置阶段与 传输阶段同时应用编码技术，并证明了该方案在1/K < M < 1 的参数范围内峰值传输 速率严格低于现有方案。 针对文件数不超过用户数（N ≤K）的场景，研究者进一步提出了放置阶段的编码 优化方案。Tian 与Chen 提出了新的放置阶段编码方案[18]，通过在用户端缓存文件片段 的线性组合（结合秩度量码与最大距离可分码），在传输阶段将其他用户的缓存内容视 为可消除的干扰加以处理，从而在部分参数范围内峰值传输速率严格低于现有方案，并 在特定参数范围内达到理论最优。Mohammadi 等人进一步针对M = (N −1)/K 的特殊 参数情形提出了新型编码方案[19]，证明当K > N ≥3 时，该方案的峰值传输速率严格 低于现有方案。 就信息论下界的改进而言，部分研究者关注到MAN 方案中的理论下界存在改进空
**English:** Yu et al. found that, in terms of the coding and optimization of the code program given by [10], there was excess during transmission. By introducing the refined analytical tool "type of request" , Yu et al., Yu et al. introduced the fine-up analysis tool "type of request" , Yu et al., by introducing all possible user requests, divided by structural characteristics, into different categories by structural characteristics, and exploring a code-code-based cache to meet the security of information. This section will describe the representative representational tasks. This section will describe the side-by-sing down-slash of each of these types of requests. Yu et al., by condling the optimal storage-rate-rate-rate-weighted gap between the most-highest and most accurate, within a given parameter, from constant times the usual number of parameters to the most accurate range, i.e. the rate of reach the lower theoretical range, the desired distribution of the power distribution system is not only the most-impive document (the most-implable transmission of the current distribution In addition, Yu et al., who extended the application scenario from a centralised system to a decentralized system, proved that, when users did not need to coordinate and independently fill the cache, the precise carming rate was still possible when they did not need to be coordinated and independently filled, the trade-off between the rate of the precise car rate and the capacity of the buffer capacity was still possible, revealing the trade-off between the precise carp rate and the buffer capacity, which revealed a two-stage coordinated coding strategy for the use of the household cache capacity, with a generalized -X-X-X-X-X-X-X-X-X-X-X-X-X-X-X-X-X-X, which was the same placement option that proved that the package could be presented with a maximum speed of coverage that could be achieved at the same time for all types of requests. Unlike the non-code- and code-to-code transfer scheme, Chen of the deployment phase of the delivery phase was not based on the need to introduce the deployment phase of the deployment of the Sahraei and Gastpara with Gahraei proposed a new coded scheme, following the non-coded placement policy of Man, which would make full use of multiple users, who might request the same file for the grouping opportunities generated by the same file, and demonstrated that the programme had the best non-coded settings within the N = 2 scenario, which were best within the non-coded settings framework, while the peak transmission rate under the non-coded settings of the programme was well below the existing scheme. Sahraei and Gastpara with Gastpar proposed a new coded scheme, following the non-coded placement strategy of Man, following the non-coding strategy of Man's program, which applied the coded technology at the time of placement and delivery phase, and which demonstrated that the programme was operating at a peak rate of transmission within the parameters of 1/K < M < 1 and was very lower than the existing one. For a scenario where the number of documents does not exceed the number of users (N ⁇ K), researchers further proposed a code for the deployment phase of the optimization phase, which would be removed to the maximum transmission margin, within the range of the current transmission parameters. et al. et al., who further proposed a new code program for the special parameter situation M = (N−1)/K for M = (N−1)/K, which further proposes a new code option for the special parameter situation for M = (N−1)/K, demonstrating that when K > N ⁇ 3 was K > N ⁇ 3, the peak transmission rate of the programme’s peak transmission rate was very strict and lower than the current programme, and that some researchers were concerned about the theoretical sub-level of the Man programme for improving the void-up under the theoretical boundaries of the Man programme, as far as improvements in the lower-informational level were concerned about improvements in the lower-level of the information theory, some researchers were concerned about the existence of an improved void-up under-theo-b blank-off-off-bane-bane under-bero-bero-b-bleroneer of the Man programme.


<a id="pdf-page-24"></a>
## PDF page 24

<a id="S071"></a>
**Original · PDF p.24:** 间。针对中心化编码缓存系统，Sengupta 与Tandon 提出了一种新的信息论下界表征技 术，在用户可请求多个文件的场景下，证明该下界在所有参数范围内严格高于现有割集 界，对速率极限提供了更为紧致的刻画，将中心化与设备间（D2D）两种传输模型下的 乘法间隙均缩小至11 倍以内[20]。Wang 等人针对MAN 方案所研究的缓存系统推导了 一种信息论下界，证明在峰值传输速率与文件流行度均匀分布下的平均传输速率两个指 标上，乘法间隙均缩小至4.7 倍[21]。针对编码缓存问题理论下界的优化研究不断推进， Ghasemi 和Ramamoorthy 通过将有向树叶子节点的最优标记问题与缓存速率下界建立 等价映射[22]，提出新型标记算法，使速率下界更为紧致，并通过分析该标记算法的结构 性质，在参数取一般值时解析量化了速率下界的改进幅度，最终将乘法间隙缩小至4 倍 以内。目前乘法间隙最小的结果来自Yu 等人，其研究针对MAN 方案所考虑的缓存系 统，通过发展新型信息论外边界技术，在峰值传输速率和平均传输速率（均匀文件流行 度）两个维度上，将乘法间隙进一步缩小至2.00884 倍以内[23]，在多种场景下进一步压 缩了乘法间隙。在文件数N 较大的重要场景下，Yu 等人精确刻画了不超过5 用户系统 的完整存储-速率权衡，其余情况则将乘法间隙缩小至2 倍以内。
**English:** Between. For the centralization code cache system, Sengupta and Tandon have proposed a new information technology for bottom-of-theory-information display techniques, which, under a scenario where users can request multiple files, demonstrate that the lower boundary is strictly above the current cut boundary within all parameters, with a much tighter capping of the speed limit, providing a more tight captioning of the speed limit, reducing the number of the ker rate gap to 11 times the number of times [20] in the transmission model of the centralization and inter-equid equipment (D2D) and the number of the cymization gap to 4.7 times Z2X in the transmission model of the D2D transmission model, reducing the number of ker-to-equi rate to a more tighter 11 times the in the transmission of the coding-buretting study of the X4-to-temped new-down-down-down-down-down-down-down-down-down-down-down-down-down-down-down-down-down-down-down- The smallest result of the current * the smallest result of the current *i. gap is derived from Yu et al., which studies the buffer system considered for the Man-Man programme, and studies the cas inter-famation gap in various settings. In the larger significant scenario of file N, Yu et al., through the development of new information technology for the external boundaries outside the IINA programme, further downs the times inter-fam gap to 2.00884 times the internal in 2.08084 times the internal , further downs the , further sub-screw the , further downs the zimaxiation gap. Under the larger significant scenario of file N, Yu et. al. Yu, and others accurately carms a full storage-rate-rate trade-rate trade of not more than 5 user systems at two dimensions, the rest will be down by two times the inter-laws gap to within two.

<a id="S072"></a>
**Original · PDF p.24:** 然而，在一般参数条件下，最优峰值传输速率和平均传输速率的精确刻画至今尚未 实现，且问题的求解复杂度随参数规模呈指数增长，通用最优编码方案的构造至今仍是 悬而未决的开放性问题。就计算机辅助精确刻画而言，Tian 提出了一套基于熵空间理论 （将系统中所有随机变量的熵值视为高维空间中的向量，利用其满足的线性不等式约束 进行分析）[24] 的计算机辅助研究方法[25]，以刻画存储-速率权衡的理论极限。该方法利 用编码缓存系统结构的对称性对线性规划问题进行规模压缩后求解，在小规模场景中计 算出紧致的外边界，基于所得结果归纳出关于最优权衡方案的普适猜想，并在数学分析 层面精确刻画了任意N 文件K = 2 用户场景下的存储-速率权衡，同时证明了N = 2 文件系统的部分最优特性。然而，由于编码缓存问题的计算复杂度随变量个数呈指数增 长，更大规模的问题仍未得到精确求解。
**English:** However, under general parameters, the precise drawing of the maximum- and average transmission rates has not yet been achieved, and the problem resolution complexity has increased exponentially with the size of the parameter size, and the construction of the universal best-com-coupled formula remains open-open issues. For computer-assisted precision illustrations, Tian proposes a set of open issues that are based on entropy-space theory (taking entropical values of all random variables in the system as vectors in high-dimensional space, using the linear differential constraints that it meets) under general parameters, and using the results to analyse the overall assumptions of the best-weighting programme, [24]'s computer-assisted research method , which accurately and mathematically describes the theoretical limits of any of the , using the storage-rate trade-rates of storage and storage K = 2 user-satted ratio, using the symmetrical reduction of the structure of the code buffer system, which proves the most favourable features of the N-2 document system, which, however, have not been more complex, and more complex, and

<a id="S073"></a>
**Original · PDF p.24:** 随后，研究者逐步将计算机辅助研究方法与具有公共信息性质的线性秩不等式[26,27] 相结合，扩大了可利用计算机精确求解的线性编码缓存问题规模，进而推导更紧致的峰 值传输速率下界。Cao 与Xu 针对N = 3 文件K = 3 用户的特定场景提出了一种结合计 算机辅助研究方法与对称性结构的新方法[28]，通过引入线性编码约束将问题规模压缩 至可处理范围：在逆定理方面，结合非香农型不等式（即熵函数满足的、无法由基本香 农不等式推导得出的约束）与计算机技术推导出更紧致的下界；在可达性方面，借助对 称的缓存放置结构大幅降低了搜索复杂度，并利用遍历方式找到了与该下界匹配的可行 方案，从而在线性编码约束下精确刻画了该场景的存储-速率权衡。然而该方法仍无法 推广至更大规模的情形，相应的编码缓存问题至今仍未得到精确求解。
**English:** The researchers then gradually combined computer-assisted research methods with linear-based methods of linear-based research with linear-type , which is a linear-lined-level variable with public information properties, to expand the scale of the linear code-cache of the problem of a linear code cache that can be solved with precision computer solutions, thereby contributing to a tighter limit of the speed of the more stringent peak-value transmission rate. The Cao and Xu specific scenarios for N = 3 document K = 3 users suggested a combination of computing-aided arithctic-aided methodology with a new method of combined computing aid research with a new method of symmem 00001 of the sym0001 Z, which reduced the scale of the problem to manageable scope by introducing linear-coded constraints, thereby accurately drawing the storage-speed ratio of the non-satra-sino-speed scenario in the reverse-orororreding context (i.e.g., the storage-speed scale has not yet been applied.

<a id="S074"></a>
**Original · PDF p.24:** 就非均匀流行度场景的推广而言，前述研究通常基于用户请求服从均匀分布的假 设，即N 个文件中每个文件被请求的概率均为1
**English:** For the promotion of the non-balanced epidemic scenario, the aforementioned study is usually based on the false assumption that the user requests compliance with a evenly distributed distribution of user requests, based on the user request for compliance with the homogenised distribution of the above study, that is, the probability that each N file in a N file is requested for each document in which the probability of being requested is 1 per document in each N file is 1 per file requested per N file per file requested per one file in N file per file requested per one probability of each file requested in each N file per one request per one of the N file per one request per one of the N file per one request per one per probability requested per request per one request per file request per request in the N file, for extension of the non-equi even-op-op-op scenario, which is usually based on the basis of the above-mentioned study based on the user request for the uniform-in-op-even-dis-even-balanced scenario

<a id="S075"></a>
**Original · PDF p.24:** N 。然而，这一假设与实际系统并不相
**English:** N. However, this assumption is not comparable with the actual system.

<a id="S076"></a>
**Original · PDF p.24:** 符：在实际应用中，文件请求频率呈现明显差异，每个文件被请求的概率通常服从某种
**English:** A: In practical application, the frequency of request for documents varies significantly in the frequency of request for documents, with the frequency of request for documents showing clear variations in their actual application, and the probability of each document being requested is usually subject to a given probability of being requested to a given document, the probability of which the requested probability of each document is requested is usually subject to a given probability to which each document is requested.


<a id="pdf-page-25"></a>
## PDF page 25

<a id="H025"></a>
### 第一章 绪论
**English:** Chapter 1 Introduction

<a id="S077"></a>
**Original · PDF p.25:** 流行度分布。为此，Maddah-Ali 与Niesen 指出当时广泛使用的” 最流行文件优先” 缓存 策略并不适用于K > 1 的多用户系统，并提出了一种新型分组编码缓存方案[29]：将流 行度相近的文件归为一组，对不同组别采用不同的缓存与传输策略，从而有效利用多用 户缓存带来的编码组播增益。随后，Saberali 等人在上述分组编码缓存方案的基础上进 一步分析了非均匀流行度场景，证明在最小化期望传输速率的目标下，分组方案中的最 优缓存策略总是呈现两分组或三分组结构[30]：最不流行的文件完全不缓存，其余文件按 组别被分配相同的缓存容量。然而，上述方案均将同一分组内的文件视为均匀分布，在 组内流行度不均匀时仍存在性能损失，因而无法达到全局最优。
**English:** In response, -Ali and Niesen noted that the "most popular document priority" cache strategy was not applicable to the multi-user system of K > 1 and proposed a new cluster code cache, [29], which would group the documents with a similar flow line into a group of files, using different cache and transmission strategies for different groups, thereby effectively using the code group benefits from the multiple user-based household cache to effectively use the additional user-based coding. Saberali et al. and others then went on to the aforementioned cluster code cache, and then went on to analyse the heterer epidemic site step by step, building on the aforementioned group code cache, and analysed the non-coalberali and others, which proved that, under the goal of minimizing the desired transmission rate, the best buffer strategy in the cluster group programme always had a loss of sexual performance under the goal of minimizing the desired transmission rate, with two or three group structures : the most popular documents were completely unrelucent, and the remaining documents were allocated the same buffer capacity. However, the above-mentioned options considered to a uniform distribution of the documents within the same subgroup group

<a id="S078"></a>
**Original · PDF p.25:** 分组方案的根本局限在于对组内流行度的均匀化近似，一旦组内各文件的被请求概 率存在差异，近似误差便不可避免，全局最优因而无从实现。若转而针对每种请求组合 分别精确刻画其对应的传输速率，则可彻底消除这一近似，在任意流行度分布下均实现 最优性能。基于这一思路，Chang 等人转而聚焦于最小规模的N = 2 文件K = 2 用户 编码缓存系统，在文件大小、缓存容量及用户偏好均可各不相同的完全异构场景下，精 确刻画了所有请求组合对应的最优传输速率，从而使峰值传输速率与任意流行度分布 下的平均传输速率均可由此统一导出，建立了比单一速率指标更为完整的理论刻画[31]。 Chang 等人指出，彻底厘清这一最小规模系统的理论极限，可为理解更大规模、更通用 的完全异构编码缓存系统奠定重要理论基础。
**English:** The fundamental limitation of the group programme is that the group programme is fundamentally limited by the apparialization of the epidemic within the group, which can be eliminated by a shift to a combination of requests, which, with each request group, accurately car precisely and precisely carves its transmission rate, and thus the transmission rate, which is the same for each request group, can be precisely defined and achieved with the best performance under any and any distribution of the epidemic. Based on this approach, Chang et al. and others turn to the smallest N = 2 file K = 2 user code cache system, which is more complete than the single rate indicator of the single rate, and which, in a completely nueric, in a completely different and exotic landscape where the size of the document, the buffer capacity and user preferences can vary in their own request combinations, the best transmission rate of each request combination can be precisely carved, so that the average transmission rate of the peak transmission rate and the rate of any random prevalence distribution can be uniformly guided, creating an important theoretical basis for a more comprehensive, generic, fully-mod-size-size-mut-mless system.

<a id="S079"></a>
**Original · PDF p.25:** 与上述对模型假设条件的放宽不同，研究者还在系统模型层面引入了安全性约束。 在付费小说、付费视频等场景下，需在允许用户访问其付费内容的同时，确保用户无 法获取任何未付费文件的信息。为此，Ravindrakumar 等人提出了安全性编码缓存模 型[32]，在编码缓存基础模型之上引入安全性约束：任何用户均不能从其本地缓存内 容与服务器广播的传输信号中，获取关于其未请求文件的任何信息。针对这一模型， Ravindrakumar 等人设计了可行的编码缓存方案，并通过推导信息论下界，证明了当缓
**English:** In contrast to the above liberalization of model assumptions, researchers have introduced security constraints at the system model level, unlike the above-mentioned liberalization of model assumptions, the researchers have introduced security constraints at the system model level. In such settings as the payment novels, pay video, etc., users need to be allowed to access their pay content while allowing users to access their pay content while ensuring that users have no way to access information on any unpaid documents while allowing users to access them to their pay content. To this end, Ravindradrakkumar et al. and others have proposed a safe code buffer model for a safe code buffer model [32], which introduces security constraints on the coding base model: no user can obtain any information about its unsolicited documents from their local cache of internal memory and transmission signals broadcast on server broadcasting. For this model, Ravindrakumar et. et. al. have designed a viable code cache program for this model, and have demonstrated by extraiating the boundaries below the information theory, that the time to slow is proof by deline information theory that, by delines the world under the information theory, it is time to be a time to use the slow information. By de

<a id="S080"></a>
**Original · PDF p.25:** {
**English:** {

<a id="S081"></a>
**Original · PDF p.25:** }
**English:** }

<a id="S082"></a>
**Original · PDF p.25:** 存容量满足M ≥1 + max
**English:** Capacity to store capacity to reach M ⁇ 1 M ⁇ 1 + + max + max + max

<a id="S083"></a>
**Original · PDF p.25:** 时，所提方案的乘法间隙不超过16 倍。此后，
**English:** at which time the proposed programme is not more than 16 times the number of times the difference between the multiplied by the multiplying gap of the method of the proposed option does not exceed 16 times the time gap. Thereafter, after which the later, the numbering gap between the times the multiplier of the proposed option does not exceed 16 times the time gap.

<a id="S084"></a>
**Original · PDF p.25:** N(K−N) (N−1)K+N , 0
**English:** N(K−N) (N−1)K+N , 0

<a id="S085"></a>
**Original · PDF p.25:** 多位研究者在该安全性框架下进一步降低子包化程度[33,34]、扩展至中继网络[35] 与D2D 通信架构[36]，安全性编码缓存研究逐步深入。
**English:** The safety code cache study is being further advanced by several researchers who have further reduced sub-concondubling levels of , expanded to the trunking network and D2D communications architecture , which are used by the D2D communications structure , and by a number of researchers to further reduce sub-conconconcertation levels , and expand to the trunking network and D2D communications architecture , which are the communications structure of the D2D communications structure.

<a id="S086"></a>
**Original · PDF p.25:** 就实际网络场景中的扩展应用而言，编码缓存理论的研究逐渐向更贴近真实部署条 件的方向延伸。在共享缓存场景下，Nath 等人针对基于地理位置的共享缓存系统[37]，在 均匀与非均匀两种用户-缓存关联模式下，对编码缓存方案与传统非编码缓存方案的峰 值传输速率进行了系统比较，揭示了在均匀关联下存在一个临界缓存容量阈值，低于该 阈值时编码缓存方案占优，高于该阈值时传统方案反而表现更佳；而在非均匀关联下， 传统缓存方案在所有缓存容量下均优于编码方案，表明用户缓存关联的均匀性对两类方 案孰优孰劣具有决定性影响。在多天线与共享缓存的结合方面，Peter 与Rajan 针对天线 数量不小于最少占用缓存节点所连用户数的场景[38]，提出了支持更多样化用户缓存关 联方式的多天线编码缓存方案，填补了该参数区间内已有方案的空白，并证明在若干特 定场景下所提方案可达到与已知最优方案相同的性能。在更复杂的天空地一体化网络场
**English:** In the shared cache scenario, Nath et al., in the case of the shared geographical-based shared buffer system [37], in the case of the uniform-and non-al even-co-co-co-co-to-co-co-co-bache association model, a systematic comparison of the coded caching programme with the peak transmission rate of the traditional non-coded cache programme, in the case of the extended application of the actual network setting, has been gradually extended from the study of the coded caching theory to a closer to the real deployment of the real deployment bars. In the case of shared cache, Nath et al. et al., in the case of shared cache, for the shared geographic-based shared buffer system , for the case of a common-comix-and-and-intracode-and-in-un-al even-al even-al even-com two user-specific scheme, a system of critical-and-sense-based-space-based-based-net-based-based-net-based, inter-band-wide, the most-wide-wide-wide-wide-


<a id="pdf-page-26"></a>
## PDF page 26

<a id="S087"></a>
**Original · PDF p.26:** 景中，Bao 等人面向该类网络中资源利用率低、存储结构复杂的挑战，将随机森林模型 引入文件流行度预测[39]，结合分组编码缓存与多级缓存容量，提出了多层去中心化编码 缓存方案，仿真结果表明该方案相较于传统非编码缓存方案可将数据吞吐量提升约4.39 倍。 综上所述，自Maddah-Ali 与Niesen 提出编码缓存基础模型以来，研究者从多个方 向对该问题展开了深入研究。然而，在完全异构框架下的精确容量刻画方面，现有结果 仍局限于Chang 等人关于N = 2 文件K = 2 用户场景的工作[31]，更大规模场景下各请 求组合对应的精确传输速率至今尚未得到刻画；在安全性编码缓存方面，现有工作尚未 将完全异构场景下逐请求组合的精确刻画方法引入安全性模型，各请求组合对应的精确 传输速率及编码方案仍是空白。针对上述两个方向展开研究，对于深入理解编码缓存问 题的理论极限、为更通用的编码方案构造提供依据，具有重要的理论价值与实际意义。
**English:** However, with regard to the precise volume encoding under a complete helming framework, the results are still limited to Chang and others’ precise model of safety modeling N = 2 file K = 2 user field work on user field scenarios, which has been based on a larger picture, requesting that the precise transmission rate corresponding to the combination of precise transmission rates has not been developed; in the context of the security code buffer storage delays, the current work will not yet be entirely different. The theoretical, generic, and technical, and the theoretical, and the theoretical, and the technical, and the technical, and the technical, and the technical, and the technical, and the technical, and the technical, and the technical, and the technical, and the technical, and the technical, and the technical, and the technical, and the technical, and the theoretical, and the technical, and the technical, and the technical, and the theoretical, and the technical, and the theoretical, and the technical, and the theoretical, and the technical, and the theoretical, and the theoretical, and the technical, and the theoretical, and the theoretical, and the theoretical, and the theoretical, and the, and the,

<a id="H026"></a>
### 1.3 本文的主要工作
**English:** 1.3 Main work of this thesis

<a id="S088"></a>
**Original · PDF p.26:** 本文主要利用计算机辅助研究方法，对N = 3 文件K = 2 用户完全异构场景下的 编码缓存问题以及N = 2 文件K = 2 用户完全异构场景下的安全性编码缓存问题展开 研究，分别精确刻画了两个场景下所有请求组合对应的最优传输速率及相应的编码缓存 方案。具体而言： 首先，在完全异构编码缓存方面，Chang 等人已精确刻画了N = 2 文件K = 2 用 户场景[31]，并指出对小规模系统的深入分析有助于归纳规律、为通用方案的构造提供 理论依据。沿着这一思路，本文将文件数由2 扩展至3，基于熵空间理论与Tian 的计 算机辅助研究方法[25]，精确刻画了N = 3 文件K = 2 用户完全异构编码缓存系统中各 请求组合对应的最优传输速率。结果表明，该编码缓存系统的存储-速率权衡由60 个基 本方案构成——每个基本方案对应一组文件大小、用户缓存容量与各请求组合下的最优 传输速率的具体取值，任意可行的编码缓存方案均可由这60 个基本方案线性组合表示， 且每个基本方案均可显式构造对应的编码缓存方案。通过将现有通用编码方案实例化至 具体场景，并与本文针对该场景所构造的方案进行对比，结果表明本文方案在峰值传输 速率、平均传输速率及期望速率三个维度上均优于现有通用方案在该场景下的实例化表 现。 其次，在安全性编码缓存方面，现有工作尚未对完全异构场景下各请求组合对应的 精确传输速率进行刻画。为此，本文将完全异构场景下的精确刻画框架推广至安全性编 码缓存模型，对N = 2 文件K = 2 用户完全异构安全性场景下的最优传输速率及相应 编码缓存方案展开研究。结果表明，在满足安全性约束的前提下，任意可行的存储-速 率权衡均由3 个基本方案构成。此外，本文还证明了在完全异构安全性场景下，最优方 案中两用户的本地缓存容量必须相等。
**English:** This paper uses mainly computer-assisted research methods to accurately encomed the best transmission rate and corresponding code cache options for all requested combinations of the two scenarios, using, inter alia, a study of code cache problems under N = 3 document K = 2 and safety code caches under a complete asithroid scenario for the user's full isomer setting and N = 2 document K = 2 document K = 2 document and the safety code cache under a complete asiomer field scenario for the user's full asi isomer setting, using computer-assisted research methods, using, inter alia, the best transmission rate ratio and corresponding code cache options for each of the two requested combinations of two scenarios, using, respectively, the following approach, the number of files is expanded from 2 to 3, based on the theory of ener space theory and Tian's calculation machine-assisted study method , with an accurate illustration of N = 2 document K = 2 user complete as a complete asy-symbs of the basic package of the transmission package, which is a basic set of 60-str-str-use-use-use-use Second, in terms of safe code caches, the work currently under way has not been carmed to the exact transmission rate corresponding to the request combinations of the full-isomer field settings. To this end, the precise frame of the present picture under the complete hetho-si-siquito scenario is extended to the safe-coded-coc cache model, which is based on the safety-codwell-codwelling model, and the optimal transmission rate under N = 2 document K = 2 and the corresponding code-cod buffer programme. The results show that any possible storage-rate-rate trade-off between the various request combinations under the complete hesi-isth-si-si-sitho-si-sisomatic scenarios is composed of three basic options. In addition, this paper also demonstrates that, under the entirely heterogenological safety scenario, the optimal local capacity of two users in the safe-s-free local buffers case must be equal between the local capacity of two users.


<a id="pdf-page-27"></a>
## PDF page 27

<a id="H027"></a>
### 第一章 绪论
**English:** Chapter 1 Introduction

<a id="H028"></a>
### 1.4 论文组织结构
**English:** 1.4 Thesis organization

<a id="S089"></a>
**Original · PDF p.27:** 本论文分为五章，各章的安排如下：
**English:** The paper is divided into five chapters, organized as follows: The present paper is presented in five chapters, which are organized as follows: The present paper is divided into five chapters, the chapters of which are organized as follows: The present paper is divided into five chapters, the chapters of which are organized as follows: The present paper is divided into five chapters, the articles are organized as follows: The present paper is divided into five chapters, the chapters of which are organized as follows: The present paper is presented in five chapters, the chapters are organized as follows: The present paper is presented in five chapters, the chapters of which are organized as follows: The present paper is presented in five chapters, the articles in five chapters, the chapters of which are organized as follows: The present paper is presented in five chapters, the present five chapters of five chapters, the articles in five chapters, the chapters of which are organized as follows: The present paper is in five chapters, the present five chapters and in five chapters, the present five chapters and the present five chapters are as follows: as follows: in the present five chapters, in five chapters, in five chapters,,

<a id="H029"></a>
### 第一章：绪论。介绍编码缓存的研究背景与国内外研究现状，说明编码缓存技术如
**English:** Chapter 1 Introduction

<a id="S090"></a>
**Original · PDF p.27:** 何利用闲时网络资源缓解流量高峰期的网络负载，沿编码方案优化、下界改进、计算机 辅助精确刻画、非均匀流行度推广与安全性扩展五条线索梳理主要研究进展，并介绍本 论文的工作内容与章节安排。
**English:** How to use free-time network resources to ease the network loads of peak traffic periods, along coding options optimization, lower-down-level improvements, computer-aided precision drawings, non-op-equi-optimization, non-op-op-in-op-op-in diffusion and safety-expand safety expansion, to mitigate peak traffic peak periods, use idle time network loads of network loads, optimized coding options, lower-down improvement, computer-aided precision-accu-accu-accu-accu-accu-pre precision drawing, non-op-op-op-op-in-un-op-op-op-op-in-un-op-op-op-op-op-op-op-in five thread threads on major research progress, and to present the work content and chapter- and chapter-page arrangements of this paper.

<a id="H030"></a>
### 第二章：编码缓存问题的基础理论。介绍编码缓存问题的基本模型与已有理论结论，
**English:** Chapter 2 ：Basic theory of coded caching。介绍编码缓存问题的基本模型与已有理论结论，

<a id="S091"></a>
**Original · PDF p.27:** 主要包括：Maddah-Ali 与Niesen 提出的编码缓存基本模型及MAN 方案、Tian 提出的计 算机辅助研究方法、Chang 等人针对两文件两用户完全异构场景的精确容量刻画，以及 用于求解高维可行解空间基本生成方向（即存储-速率权衡的基本构成方案）的面点转 换算法。
**English:** The main features include: the basic model of the code cache basic model and the Man-MAN programme proposed by -Ali and Niesen and the Man-Man programme, the computer-based algorithm-aided research methodology proposed by Tian, the methodology for computer-based computing aid research proposed by Tian, precise volume-scale cap-accucing by Chang et al. et al. for a complete amsithiomeric scenario for two users of both documents, and face-point conversion methods for the solution of the basic spatial-based generation orientation (i.e., the basic component of the storage-rate-rate trade-rate balance) of the basic spatial-based generation direction (i.e., the basic composition of the storage-rate trade-rate trade-off) of the high-fet-fets-fetwicken-fetreversion method.

<a id="H031"></a>
### 第三章：三文件两用户完全异构情况下的编码缓存研究。基于计算机辅助研究框架，
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S092"></a>
**Original · PDF p.27:** 列举该模型需满足的所有紧致线性约束，通过面点转换算法求解全部基本生成方向，为 每个生成方向构造对应的编码缓存方案，并与现有方案进行对比，分析峰值传输速率、 平均传输速率及期望速率三个维度下的性能。
**English:** List all the tight linear constraints that the model is required to satisfy by listing all the tight linear constraints that the model is required to meet, to solve all the basic generation orientations by means of face point conversion algorithms, to solve all the basic generation orientations by means of face point conversion algorithms, to construct a corresponding code-cod cache program for each generation direction, to construct the corresponding code caches corresponding to each generation direction, and to compare them with existing programmes, to analyse performance at the peak transmission rate of the peak transmission rate, the average transmission rate, and the expected rate of transmission at three dimensions, in a performance analysis under three dimensions: the peak transmission rate, the average transmission rate of average transmission rate, and the expected rate of expected rate.

<a id="H032"></a>
### 第四章：两文件两用户完全异构情况下的安全性编码缓存研究。将第三章的求解框
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="S093"></a>
**Original · PDF p.27:** 架推广至安全性编码缓存模型，列举包含安全性约束在内的所有紧致线性约束，通过面 点转换算法求解基本生成方向并构造对应编码缓存方案，分析该模型下的峰值传输速率 与平均传输速率，并证明最优解中两用户本地缓存容量相等的必要性。
**English:** racks are extended to a secure safety code cache model, which lists all tight linear constraints that include security bindings, solves the basic generation direction of the basic generation and construct the corresponding code-cod cache program by means of face point conversion algorithms to solve the basic generation direction and construct the corresponding code buffers cache program by means of face-point conversion algorithms to solve the basic generation orientation and construct the corresponding code-cocoded caching program, analyzes the peak transmission rate of the peak transmission rate under the model and the average transmission rate of the average transmission rate under the model, and demonstrates the necessity of optimally equalizing the local-level cache capacity of two users in the two uses. The need to match the local-level cache capacity of the two users in the same mode of maximum-opt two uses is equal to average transmission rate, and to demonstrate the optimal need to equal the same local-based cache capacity of the two users.

<a id="H033"></a>
### 第五章：总结与展望。对本文的工作进行总结，并对后续可延伸的问题规模与应用
**English:** Chapter 5 Conclusions and outlook

<a id="S094"></a>
**Original · PDF p.27:** 场景进行展望。
**English:** The scenes are looking for the future.


<a id="pdf-page-28"></a>
## PDF page 28


<a id="pdf-page-29"></a>
## PDF page 29

<a id="H034"></a>
### 第二章编码缓存问题的基础理论
**English:** Chapter 2 Basic theory of coded caching

<a id="H035"></a>
### 2.1 引言
**English:** 2.1 Introduction

<a id="S095"></a>
**Original · PDF p.29:** 本章介绍编码缓存问题的基本模型与已有结论。首先介绍编码缓存问题的一般化研 究方法，在任意文件数N 与任意用户数K 的情况下，构造编码缓存方案并推导传输速 率的理论下界，本章将介绍若干主流的编码缓存方案与理论下界；随后介绍Tian 提出 的基于计算机辅助的研究方法[25]，该方法从小规模的编码缓存问题出发进行求解，希 望通过完成足够多的小规模问题的编码方案与理论下界的精确刻画，找到可推广至更大 规模问题的规律；最后介绍Chang 等人在文献[31] 中对N = 2 文件K = 2 用户完全异 构场景下编码缓存问题的求解思路，并将Chang 等人的求解思路与Tian 的计算机辅助 研究方法相结合，再加上学术界广泛采用的面点转换算法，尝试将Chang 等人的工作推 广至N = 3 文件K = 2 用户的规模。
**English:** This chapter presents the basic model and conclusions of the code cache problem. The generalization study on the code cache problem is first described. The methodology is first described. The methodology is to construct the code cache program and the lower theoretical boundary of transmission speed, in the context of the theory of the number N of any file and the number K of any user, and the lower-of-theory of the coded caching rate, which will describe several mainstream code cache options and the lower-theory of theory; it will then present the idea of the solution to the computer-based research methodology [25], proposed by Tian, which is based on computer-assisted research methodology , which is based on small-scale code caches, which is a solution to the problem of the code cache under a completely different user-based configuration setting, which is a solution from the small-scale problem of code cache, which is a combination of the method of computer-assisted research by Chang et al., which is combined with the precise drawing of the lower-of-theorical scale, which is widely used by academics, and attempts to expand the work

<a id="H036"></a>
### 2.2 编码缓存问题的基本模型
**English:** 2.2 Basic model of coded caching

<a id="S096"></a>
**Original · PDF p.29:** Maddah-Ali 与Niesen 在文献[10] 中考虑一个由一台中央服务器通过共享的无差错 链路连接到K 个用户的系统，如图2-1所示，中央服务器可以访问一个包含N 个文件 W1, . . . , WN 的数据库，每个文件大小为F 比特。每个用户k 拥有一个独立的缓存Zk， 其容量为MF 比特，其中M ∈[0, N] 是一个实数。 系统运行分为两个阶段：放置阶段和传输阶段。在放置阶段，用户可以访问整个文 件数据库W1, . . . , WN，并据此填充其缓存Zk 的内容。在传输阶段，只有服务器可以访 问文件数据库。每个用户k 请求数据库中的一个文件Wdk，服务器得知这些请求后，通 过共享链路发送一个信号X(d1,...,dK)，其大小为RF 比特，其中R 是一个固定的实数。称 RF 为链路的负载，R 为链路的速率。每个用户k 利用其缓存内容Zk 和从共享链路接 收到的信号X(d1,...,dK)，尝试重构其请求的文件Wdk。 对于给定的请求d1, . . . , dK，如果每个用户k 都能以高概率（当F 足够大时）恢复 其所需文件Wdk，则称存储-速率对(M, R) 对该请求是可达的。如果该存储-速率对对于 传输阶段中所有可能的请求d1, . . . , dK 都是可达的，则称(M, R) 是可达的。最后定义 R∗(M) 为使(M, R) 可达的最小速率R。函数R∗(M) 描述了编码缓存问题的存储-速率 权衡。目标是刻画这一权衡关系，即找到在共享链路上满足所有可能请求所需的最小传 输速率。 设(Wn)N
**English:** Each user k has an independent cache Zk, with a capacity of MF bit, M ⁇ [0, N] is considered a number of items in the literature [10]. The system operates in two phases: the placement phase and the delivery phase, which links to K-user systems that are K-user systems that can access a database containing N files W1, ........, ., WN, WN, and each file size Fbit. ..., WN database, each file size of each file size Fbit. During the placement phase, the user can access the entire file database W1, ..........., ., WN, the size of which is RF-sized, a fixed signal for each user. (dd. , X. X.R. , a fixed signal for each user. X.R. X., a fixed signal. X. X. X. dK, if each user k can restore Wdk's required file at a high probability (when F is large enough) at a high probability (when F is large enough), the storage-rate is known to be available for the request (M, R) and the storage-rate is known to be (M, R) if the storage-rate is available for the request (M, R) if each user k is able to restore Wdk's required file. If the storage-rate is available for the request that is likely to be requested during the transfer stage, dK is available for the request d1, ... ... ... ... ... ... ..., dK is available, and the dK is available, M, RK is available. Final definition R*(M) is the minimum speed R to make (M, R) available. Function R*(M) describes the storage-rate of the code cache problem. The objective is to encry this trade-off relationship, that is to find the minimum transmission rate required to meet all possible requests on the shared chain path. Set (Wn) N. Set (Wn) N.

<a id="S097"></a>
**Original · PDF p.29:** n=1 为N 个独立的随机变量，每个均匀分布在
**English:** n==1 n=1 is N for N of a separate random variable with each evenly distributed in a uniform distribution of each evenly distributed and distributed in a separate random variable with each evenly distributed distribution of each evenly distributed variable with a separate random variable for N, each evenly distributed in a even distribution of each evenly distributed distribution in a uniform distribution of each even distribution = 1 for N= 1 for N

<a id="E001"></a>
**Equation E001 · PDF p.29 · low confidence**

**Original source text:** [2F] ≜{1, 2, . . . , 2F}

![Original equation E001](assets/equations/E001.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-30"></a>
## PDF page 30

<a id="C001"></a>
**Source caption · PDF p.30:** 图2-1 模型示意图
**English caption:** Figure 2-1 Model schematic

![Figure F001, PDF p.30](assets/figures/fig-2-1.png)

Figure labels are preserved in the original crop; the caption translation is supplied above.

<a id="S098"></a>
**Original · PDF p.30:** 上，其中F ∈N。每个Wn 表示一个大小为F 比特的文件。一个(M, R) 缓存方案由K 个放置函数、N K 个传输编码函数和K · N K 个解码函数组成。 K 个放置函数
**English:** Up, of which F ⁇ N is F ⁇ N. Each Win is a file with a size Fbit size of Fbits. A (M, R) cache option for a (M, R) cache is made up of K (K) place-in function, NK (NK) transfer code function for NK transmission code function, and K. NK (K) coding function for K. K (K) K (K) place-in settings function for K (K) place-in-place-in function for K (K) installed function for K (K) for K. K (K) for K. K. K. K. K. K. K. K. K. K. K. place-in settings function for K. K. K. K. K. K. K. K. place-in settings function for each place-in function.

<a id="E002"></a>
**Equation E002 · PDF p.30 · low confidence**

**Original source text:** ϕk : [2F]N →[2[FM]]

![Original equation E002](assets/equations/E002.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S099"></a>
**Original · PDF p.30:** 在放置阶段将文件W1, . . . , WN 映射为用户k ∈[K] 的缓存内容
**English:** ..., WN, WN maps the cache content of the W1, ...., WN, WN, WN, cache content of the W1, ..., WN, and WN, which maps the cache content of the user k ⁇ ⁇ [K] of k ⁇ [k]_k], in the placement stage, to map the W1, ..., .., .., .., ., ., ., ., WN cache content of the WN, which is mapd as a user k ⁇ ⁇ [K] [k] k ⁇ [k] [k] [k]], .. while the storage stage is in the placement stage to use the file W1, ....... . . . . . . . . . . . , . , . . . . , . . . . . . . .,WN, , , ,WN ,

<a id="S100"></a>
**Original · PDF p.30:** Zk ≜ϕk(W1, . . . , WN)
**English:** Zk ≜ϕk(W1, . . . , WN)

<a id="S101"></a>
**Original · PDF p.30:** N K 个传输编码函数
**English:** NNN K of transmission transport code-to-to-to-co-coding function NN K of transmission-to-to-to-co-coding function NNK K of transmission-to-to-to-co-coding-coding function NNN K of transmission-to-to-to-co-coding-coding function of the transport-coding function NNNN K of transmission-to-to-co-coding-coding-coding function of the transport-coding function of NNN K of the transmission-to-to-to-co-coding-coding-coding function NNNN K of transmission-NN-K of transmission-N-K of transmission-to-to-to-ID-co-coding-coding-coding function NNNN K of to-NN K of transmission-to-to-ID-ID-co-coding function NNN K of-K of to-N K of transmission-to-to-to-to-to-to-to-to

<a id="E003"></a>
**Equation E003 · PDF p.30 · low confidence**

**Original source text:** ψ(d1,...,dK) : [2F]N →[2[FR]]

![Original equation E003](assets/equations/E003.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S102"></a>
**Original · PDF p.30:** 在传输阶段将文件W1, . . . , WN 映射为共享链路的输入
**English:** W1, ..........., WN maps the file W1,... .., .., WN map as input for shared-sharing links to the input of the shared-sharing links link to the W1, .........., ., ., ., WN map as input for the shared-sharing links link to the shared-sharing links. ......., .., ., . ., . ., WN map as WN at the transfer stage during delivery phase to the transfer phase. , . . ., . ., . ., . . , . . , . , WN map the file W.W., ., WN map as input for the shared links of the shared links to the shared connection of the file W1, the file W1, .. . ............,

<a id="S103"></a>
**Original · PDF p.30:** X(d1,...,dK) ≜ψ(d1,...,dK)(W1, . . . , WN)
**English:** X(d1,...,dK) ≜ψ(d1,...,dK)(W1, . . . , WN)

<a id="S104"></a>
**Original · PDF p.30:** 以响应请求(d1, . . . , dK) ∈[N]K。最后，K · N K 个解码函数
**English:** In response to request (d1, ......, ., dK) ⁇ [N]K. At the end, K. NK's decoding function for K.NK. Finally, K. NK K has decoding function for K.NK. Finally, K. NK has decoding function decoding.

<a id="E004"></a>
**Equation E004 · PDF p.30 · low confidence**

**Original source text:** µ(d1,...,dK),k : [2[RF]] × [2[FM]] →[2F]

![Original equation E004](assets/equations/E004.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S105"></a>
**Original · PDF p.30:** 将用户k ∈[K] 从共享链路接收到的信号X(d1,...,dK) 及其缓存内容Zk 映射为对其请求文 件Wdk 的估计
**English:** Map the signal X (d1,......,dK) received from the user k ⁇ [K][K] from the shared links from the signal X (d1,...,...,dK) and its cache content Zk of Zk K cache content Zk map as an estimate of the estimated value of its request document file Wdk for its Wdk request document Wdk for its Wdk estimate of its Wdk request documentation document Wdk for its request file. X(d1,......,dK) and its cache content Zk map to an estimate of its estimated estimate for its Wdk request documentation file Wdk for its request file Wdk

<a id="S106"></a>
**Original · PDF p.30:** ˆW(d1,...,dK),k ≜µ(d1,...,dK),k(X(d1,...,dK), Zk)
**English:** ˆW(d1,...,dK),k ≜µ(d1,...,dK),k(X(d1,...,dK), Zk)

<a id="S107"></a>
**Original · PDF p.30:** 错误概率定义为
**English:** Error probability is defined as the error probability of an error probability defined as the error probability of an error probability defined as the error probability of an error is error probability defined as the error probability of error probability defined as the error probability is error probability defined as the error probability of an error probability defined as the error probability of an error probability defined as the error probability is error probability defined as the error probability of an error probability defined as the error probability test probability is error probability defined as the error probability test probability defined error probability is the error probability test error

<a id="S108"></a>
**Original · PDF p.30:** )
**English:** )

<a id="S109"></a>
**Original · PDF p.30:** ( ˆW(d1,...,dK),k̸ = Wdk
**English:** ( ˆW(d1,...,dK),k̸ = Wdk

<a id="E005"></a>
**Equation E005 · PDF p.30 · low confidence**

**Original source text:** k∈[K] P

![Original equation E005](assets/equations/E005.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E006"></a>
**Equation E006 · PDF p.30 · low confidence**

**Original source text:** max (d1,...,dK)∈[N]K max

![Original equation E006](assets/equations/E006.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S110"></a>
**Original · PDF p.30:** 定义2.2.1. 若对于任意ϵ > 0 和足够大的文件大小F，存在一个(M, R) 缓存方案使得错 误概率小于ϵ，则称(M, R) 是可达的。定义存储-速率权衡
**English:** Definition 2.2.1. Definition 2.2.1. If there is a (M, R) cache program (M, R) for any < > 0 > > 0 and a file size F of sufficient size > 0 and a file size F of sufficient size to have a (M, R) cache program that makes error less likely error probability of error than tsium less than error probability is less than tsium, then (M, R) is a (M, R) is achievable. Define storage-rate-rate trade-rate balance is a desirable (M, R) if you have an (M, R) cache program that makes error less error probability less than a mis error probability than a tsium. Define storage-rate ratio for storage-rate trade.

<a id="S111"></a>
**Original · PDF p.30:** R∗(M) ≜inf{R : (M, R) 是可达的}
**English:** (M) ⁇ R*(M) ⁇ inf{R: (M,R) is an accessible ⁇ (M,R) is ⁇ inf{R: (M,R) is an available ⁇ .


<a id="pdf-page-31"></a>
## PDF page 31

<a id="H037"></a>
### 第二章 编码缓存问题的基础理论
**English:** Chapter 2 Basic theory of coded caching

<a id="H038"></a>
### 2.3 编码缓存问题的一般化研究方法
**English:** 2.3 General methods for coded caching

<a id="H039"></a>
### 2.3.1 Maddah-Ali 与Niesen 的编码方案与重要结论
**English:** 2.3.3.1 2.3.3.3.1 The coding program and key conclusions of -Ali and Niteen coding options and key conclusions of -Ali and Niesen coding options and key conclusions and important conclusions of -Ali and Niteen and Niesen

<a id="S112"></a>
**Original · PDF p.31:** Maddah-Ali 与Niesen 提出了一种编码缓存方案，该方案通过在放置阶段精心设计 缓存内容，使得在传输阶段能够通过编码多播传输同时满足所有用户的请求，从而在本 地缓存增益之外，额外获得全局缓存增益。 考虑一个包含N 个文件、K 个用户的系统，每个用户拥有容量为M 个文件的缓存。
**English:** -Ali and Niesen have proposed a code cache program, which, by carefully designing the cache content at the placement stage, allows all users to request to be met at the transfer stage by coding multiple-b over-trans over-trans over-trans over transmission, while meeting all user requests while all users ' requests at the time of coding multiple-b over-b over-broadcasting, thereby obtaining an additional global cache gain in addition to the local cache gain. Consider a system with N files, K- and K-users, each user with a storage capacity of M-files. Consider a system with N-, K- and K-user, with each user holding a cache of M-files. Each user has a capacity of M-files. Considering a system with N-, K- and K-user-user-user, with each user with a storage capacity of M-files. Each user holding a storage of M-files. Each user has a cache. Each user has a storage. Each user has a storage. Each user with a total M-M file capacity.

<a id="S113"></a>
**Original · PDF p.31:** ) 定义参数t = MK/N，并假设t 为整数，且1 ≤t ≤K−1。在放置阶段，每个文件被分割为 (K 个大小相等的子文件。对于文件Wn，其子文件记为Wn = (Wn,T : T ⊂[K], |T | = t)， t 其中[K] = {1, . . . , K}。子文件Wn,T 被放置在所有用户k ∈T 的缓存中。每个用户缓 存的总大小为
**English:** ) Defines the parameter t = MK/N, assuming t as inte = MK/N, and assumes t to inte and 1 ⁇ t ⁇ K ⁇ K−K−1. Dur the placement stage, each file is split into (K-K-sized and equal-sized sub-files). For the file Wn, its sub-file is registered as Wn = (Wn, T: T: ⁇ T ⁇ [K], ⁇ T ⁇ T ⁇ ⁇ T=T), t of which [K][K][K]= {1, ........, K}, K}. Subfile Wn, T ⁇ , is placed in the cache of all users k ⁇ T. The total size of each user cache is the total size of the total cache. The total size of the total memory is stored by each user cache.

<a id="S114"></a>
**Original · PDF p.31:** )
**English:** )

<a id="S115"></a>
**Original · PDF p.31:** (K −1 N
**English:** (K −1 N

<a id="S116"></a>
**Original · PDF p.31:** ) = F · Nt · F (K
**English:** ) = F · Nt · F (K

<a id="S117"></a>
**Original · PDF p.31:** t −1
**English:** t −1

<a id="S118"></a>
**Original · PDF p.31:** K = FM
**English:** K = FM

<a id="S119"></a>
**Original · PDF p.31:** t
**English:** t

<a id="S120"></a>
**Original · PDF p.31:** 满足缓存容量约束。在传输阶段，设用户k 请求文件Wdk。对于每个大小为t + 1 的用 户子集S ⊂[K]，服务器发送XOR 编码信号⊕
**English:** The cache capacity limit is met. At the transfer stage, set the user k to request file Wdk for Wdk. For each user sub-sause family set of t + 1 size t + 1, the server sends XOR code XOR coded signal ⁇ ⁇ syt ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ [K] for each user box S ⁇ ⁇ [K] S ⁇ ⁇ ⁇ ⁇ [K], the server sends the server to send the XOR code XOR XO coding signal ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ [K] for each household set S ⁇ ⁇ [K] [K] of XOR coded signal XO XOR XO Xyt Xo signal ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ g at the transfer stage. during the transfer stage. at the transfer stage. at the transfer stage. at the transfer stage

<a id="S121"></a>
**Original · PDF p.31:** s∈S Wds,S\{s}。每个编码包的大小为 F (K
**English:** S ⁇ S ⁇ SWds, Wds, S\\S\\S ⁇ s, S\\S ⁇ s}. The size of each en package is F ( KK K-K-S/S_S_S. The size F (F) ( ) size F (F) (F) (F) (F) (F) (F) (F) (F) (F) (F) (F) (F) (F) (F) (F) (F) (F) (F) (F ( K) size of each en package.

<a id="S122"></a>
**Original · PDF p.31:** )
**English:** )

<a id="S123"></a>
**Original · PDF p.31:** t ) 比特，总传输比特数为 ( K
**English:** Bit (bit) bit, total transmission bit number (K (K t) bit, total transmission bit number (K) (K transfer bit number) for total transmission bit number of bit number (K (K t) bit (bit) bit, total transfer bit number of bit number (K transmission) bit, total transfer bit number of bit number (K (K) bit) bit, total transmission number of bit number (K transmission bit number of bit number (K) (K bit)

<a id="S124"></a>
**Original · PDF p.31:** ) = F · K −t · F (K
**English:** ) = F · K −t · F (K

<a id="S125"></a>
**Original · PDF p.31:** t + 1
**English:** t + 1

<a id="S126"></a>
**Original · PDF p.31:** t + 1
**English:** t + 1

<a id="S127"></a>
**Original · PDF p.31:** t
**English:** t

<a id="S128"></a>
**Original · PDF p.31:** 因此，归一化传输速率为
**English:** Therefore, the normalized re-di Normalization transmission rate for the normalized transport transfer conversion (NDCD) is therefore at the rate of the normalized transport transfer rate (NDCD) conversion transfer rate (NDCD) rate of transport conversion (NDCD) conversion rate of velocity rate of transport conversion (NDCD) conversion (NDCD) rates at the rate of normalized transport transmission speed at the rate of normalized transport transmission rate (RCD rate of normalized transport transmission rate ( (RCD) rates) rates of velocity rate of normalized transport at the rate of speed of normalized transport, therefore, therefore, the rate of the normalized transport transfer rate of transport rate of speed of transport at the rate of normalized transport, is therefore, therefore, the normalizingized transport transfer rate of normalized transport, de

<a id="S129"></a>
**Original · PDF p.31:** RC(M) = K −t
**English:** RC(M) = K −t

<a id="S130"></a>
**Original · PDF p.31:** t + 1
**English:** t + 1

<a id="E007"></a>
**Equation E007 · PDF p.31 · low confidence**

**Original source text:** = K · 1 −M/N

![Original equation E007](assets/equations/E007.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E008"></a>
**Equation E008 · PDF p.31 · low confidence**

**Original source text:** 1 + KM/N (2.1)

![Original equation E008](assets/equations/E008.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S131"></a>
**Original · PDF p.31:** 每个用户k 已知其缓存中的所有子文件，对于每个子集S，用户k 从接收到的XOR 信 号中减去所有已知项，即可解出缺失的子文件Wdk,S\{k}，从而完整重构其请求的文件。
**English:** Each user k each of the sub files in its cache that is known to all subfiles in its cache is known to its cache, and for each sub-set S, user k takes all known items from the XOR message number received from the received XOR message number to subtract all known items from the XOR message number, which will remove the missing subfile Wdk, S\\S ⁇ k}, and thus complete the full re-reconstru to the requested file. The missing subfile Wdk, S ⁇ k}, S ⁇ k}, thereby re-assessss the requested file. The missing subfile Wdk, S ⁇ k}, and thus complete the requested file. The complete re-reconstrut its requested file. The complete document is re-reconc the requested file. The complete file.

<a id="S132"></a>
**Original · PDF p.31:** 例2.3.1. 考虑一个包含N = 3 个文件（记为A, B, C）和K = 3 个用户的系统，每个用 户缓存容量为M = 1 个文件。此时t = MK/N = 1。在放置阶段，每个文件被分割为 (3 = 3 个子文件：A = (A1, A2, A3)，B = (B1, B2, B3)，C = (C1, C2, C3)。用户k 的缓
**English:** Example 2.3.1. Consider a system containing N = 3 files (re recorded as A, B, C) and K = 3 users, each using a household cache capacity of M = 1 file, taking into account a system of N = 3 files (re recorded as A, B, C) and K = 3 users, each using a household c Cache capacity of M = 1 document. This time t = MK/ . At the placement stage, each file is divided into (3 = 3 sub-files: A = A1, A2, A2, A3), B = A = A1; A1, B2, B3 = (B1, B2, B3), C = C = (C1, C2, C3, C3.

<a id="H040"></a>
### 1 )
**English:** 1 )

<a id="S133"></a>
**Original · PDF p.31:** 存内容为Zk = (Ak, Bk, Ck)。在传输阶段，假设用户1、2、3 分别请求文件A, B, C。对 于每个大小为t + 1 = 2 的用户子集，服务器发送XOR 编码信号：
**English:** Storage is Zk = Zk = (Ak, Bk, Ck, Ck). Dur delivery phase, assuming that users 1, 2 and 3 request files A, B, C, C, at the transmission stage, the user assumes that the user requests files A, B, B, C, and A, B, C, respectively. For the user subset set of t + 1 = 2 for each size of t + 1 = 2, the server sends XOR code coded signal: XOR coded signal: XOR coded signal: XOR X/ XOR coding signal: XOR XO X: 2 for each user subset set of t + + 1 = 2 size, the server sends the server sent the XOR coding signal: XOR X: 2 X: 2 X = 2 = 2 for the server to send the server: X coding: X: X

<a id="S134"></a>
**Original · PDF p.31:** X(1,2,3) = (A2 ⊕B1, A3 ⊕C1, B3 ⊕C2).
**English:** X(1,2,3) = (A2 ⊕B1, A3 ⊕C1, B3 ⊕C2).

<a id="S135"></a>
**Original · PDF p.31:** 用户1 缓存中已有A1，利用缓存中的B1 从第一个信号A2 ⊕B1 中解出A2，利用缓存 中的C1 从第二个信号A3 ⊕C1 中解出A3，从而恢复完整文件A。类似地，用户2 和3 可分别恢复B 和C。传输速率为R = 1，而由式(2.1) 计算得RC(1) = 3 · 1−1/3
**English:** User1 has A1 in the cache, using B1 in the cache to remove A2 from the first signal A2 ⁇ B1 using B1 in the cache, and C1 in the cache using C1 in the cache to remove A3 from the second signal A3 ⁇ C1 A3 from A3 ⁇ C1 in the second signal A3 ⁇ C1 to restore the complete file A. Similarly, users 2 and 3 can restore B and C to the full file A. Transmission speed is R = 1, while RC(1) = 3 . 1-1-1/3/3/3 X calculated by the RRC(1) = 3 1 3 = 3 1 C, respectively. Transfer rate R = 1 = 1 and C, respectively, is R (1) = 1 and C, calculated by , calculated by RC(1) = 3 1− 1/3/3/3

<a id="E009"></a>
**Equation E009 · PDF p.31 · low confidence**

**Original source text:** 1+3/3 = 1，与

![Original equation E009](assets/equations/E009.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S136"></a>
**Original · PDF p.31:** 示例结果一致。
**English:** The example is given with the same result. The results are consistent.


<a id="pdf-page-32"></a>
## PDF page 32

<a id="C002"></a>
**Source caption · PDF p.32:** 算法2.1 编码缓存方案
**English caption:** Algorithm 2.1 Coded caching scheme

<a id="S137"></a>
**Original · PDF p.32:** 1: procedure 放置(W1, . . . , WN) 2: t ←MK/N
**English:** 1: procedure 放置(W1, . . . , WN) 2: t ←MK/N

<a id="E010"></a>
**Equation E010 · PDF p.32 · low confidence**

**Original source text:** 3: T ←{T ⊂[K] : |T | = t}

![Original equation E010](assets/equations/E010.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S138"></a>
**Original · PDF p.32:** 4: 对于n ←1 to N 执行 5: 将文件Wn 分割为(Wn,T : T ∈T)，每个子文件大小相等 6: 结束对于 7: 对于k ←1 to K 执行
**English:** 4: Execution 5: for n ⁇ 1 to N for execution 5: Splits the file Wn from Wn (Wn, T: T: T ⁇ T) and equals the size of each subfile equal to 6: End for execution for 7: for k ⁇ 1 to K for execution for k ⁇ 1 to K for execution 5: Splits the file Wn from Wn in Wn, T: T: T ⁇ T (W: T ⁇ T) and splits the file Wn to (Wn, T: T ⁇ T) and each subfile equal size equal to 6: End for execution for 7:: End for execution for k ⁇ 1 to K for execution for k ⁇ 1 to K for execution 7.:: Execution for k ⁇ 1 to K for k:k for execution for k ⁇ 1 to K for execution for k:k to K

<a id="E011"></a>
**Equation E011 · PDF p.32 · low confidence**

**Original source text:** 8: Zk ←(Wn,T : n ∈[N], T ∈T, k ∈T )

![Original equation E011](assets/equations/E011.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S139"></a>
**Original · PDF p.32:** 9: 结束对于 10: 结束procedure 11: procedure 交付(W1, . . . , WN, d1, . . . , dK) 12: t ←MK/N
**English:** 9: End for 10: End Procedure 11: Procedure Delivery (W1, .... . . ., ., . ., . ., ., ., d1, . . ., d1, . . . ., dK) 12:t ⁇ MK/ NKDK 12: t ⁇ MK/ N/ . . . . . . . . , . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . dK) 12: t ⁇ MK/ . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

<a id="E012"></a>
**Equation E012 · PDF p.32 · low confidence**

**Original source text:** 13: S ←{S ⊂[K] : |S| = t + 1}

![Original equation E012](assets/equations/E012.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S140"></a>
**Original · PDF p.32:** )
**English:** )

<a id="S141"></a>
**Original · PDF p.32:** (⊕
**English:** (⊕

<a id="S142"></a>
**Original · PDF p.32:** 14: X(d1,...,dK) ←
**English:** 14: X(d1,...,dK) ←

<a id="E013"></a>
**Equation E013 · PDF p.32 · low confidence**

**Original source text:** k∈S Wdk,S\{k} : S ∈S

![Original equation E013](assets/equations/E013.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S143"></a>
**Original · PDF p.32:** 15: 结束procedure
**English:** End of Procedureccidedurec CP OD CP CPcededuredured CP CPccededuredPro-Cededured

<a id="S144"></a>
**Original · PDF p.32:** 他们从信息论角度对缓存问题进行了刻画，给出了可达速率的下界，并证明了所提 方案在常数因子内达到最优。对于M ∈{0, N/K, 2N/K, . . . , N}，作者证明了以下速率 是可达的：
**English:** They have enfigmaticly enfigmatically encapsiming the cache problem, giving the lower limit of the reach rate and proving that the proposed solution is optimal within the constant factor. For M ⁇ ⁇ 0, N/K, N/K, 2N/K, 2N/K, ... ..., , N}, the author has demonstrated that the following rates are achievable: for M ⁇ ⁇ 0, N/K, 2N/K, ... ..., N}, the author has proved that the following rates are achievable: the following rates are available:

<a id="S145"></a>
**Original · PDF p.32:** }
**English:** }

<a id="E014"></a>
**Equation E014 · PDF p.32 · low confidence**

**Original source text:** (2.2)

![Original equation E014](assets/equations/E014.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E015"></a>
**Equation E015 · PDF p.32 · low confidence**

**Original source text:** RC(M) = K · (1 −M/N) · min

![Original equation E015](assets/equations/E015.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E016"></a>
**Equation E016 · PDF p.32 · low confidence**

**Original source text:** { 1 1 + KM/N , N K

![Original equation E016](assets/equations/E016.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S146"></a>
**Original · PDF p.32:** 对于一般的M ∈[0, N]，该速率的下凸包络是可达的。作者使用割集界推导出任意缓存 方案必须满足的下界：
**English:** For the normal M ⁇ [0, N] [0, N], the lower cont times the rate is accessible. Authors use the cut-back boundary to derive any arbitrary cache using the cut-back boundary to derive any arbitrary cache. The lower limit that the program must satisfy: Bottom that the program must satisfy: The bottom limit that the program must satisfy:

<a id="S147"></a>
**Original · PDF p.32:** (
**English:** (

<a id="S148"></a>
**Original · PDF p.32:** )
**English:** )

<a id="E017"></a>
**Equation E017 · PDF p.32 · low confidence**

**Original source text:** (2.3)

![Original equation E017](assets/equations/E017.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E018"></a>
**Equation E018 · PDF p.32 · low confidence**

**Original source text:** R∗(M) ≥ max s∈{1,...,min{N,K}}

![Original equation E018](assets/equations/E018.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S149"></a>
**Original · PDF p.32:** s − s ⌊N/s⌋M
**English:** s − s ⌊N/s⌋M

<a id="S150"></a>
**Original · PDF p.32:** 通过比较可达速率(2.2) 与下界(2.3)，证明了所提方案在常数因子内达到信息论最优：
**English:** The comparison of the reachable rate by comparing the rate of achievement rate with the lower limit demonstrates that the proposed programme is excellent for information in constant-digit factors to achieve the best infosynthesic in the constant-digit factor: the excellent information theory in the proposed programme is best achieved within constant-digit factors: the best in information theory in the proposed programme: the best in constant-digit factors: the best in constant-digit factor: the best in information theory in the proposed option is the best in constant-digit factors: the best in constant-digit factor: the best in constant-digit factor in the constant-sum factor.

<a id="E019"></a>
**Equation E019 · PDF p.32 · low confidence**

**Original source text:** 1 ≤RC(M) R∗(M) ≤12, ∀N, K, M ∈[0, N] (2.4)

![Original equation E019](assets/equations/E019.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S151"></a>
**Original · PDF p.32:** 数值模拟表明，实际比值通常不超过5。特别地，当N = K = 30，M = 10 时，传统非编码 缓存方案的速率为RU = 20，而编码缓存方案的速率为RC = 30· 1−10/30 1+30·10/30 = 30· 2/3 11 ≈1.8， 编码缓存方案的速率约为传统方案的1
**English:** The numerical simulations indicate that the actual margin is usually no more than 5. In particular, when N = , , , the rate of the traditional non-coding Cache program is RU = 20 at RU = 20, while the rate of the coded caching program is RC = 30: RC = 30: 1-10/30 1-10/30 1 -10/ 10/30 1 + 30 + 30 10/30 10/30 = 30 2/31 11 ⁇ 1.8, in particular, at N = , X, the rate of the coded caching program is about 1 in the traditional programme, and the rate of the coded caching programme is about 1 in the traditional programme, at a rate of coded caching programme cc programme at about 1 in the traditional programme 1 of the traditional programme traditional 10/10/10 + 30 + 30 + 30 + 30 = 30 = 30 = 30 =

<a id="S152"></a>
**Original · PDF p.32:** 11，充分展示了全局缓存增益的效果。
**English:** 11, the effects of global-wide cache incremental gains are fully demonstrated.

<a id="S153"></a>
**Original · PDF p.32:** Maddah-Ali 与Niesen 的工作首次揭示了全局缓存增益的存在：即使各用户独立缓 存且不合作，系统的总缓存容量KM 对性能起决定性作用。该增益源于在放置阶段创 造的多播传输机会，使得在传输阶段即使所有用户请求不同文件，也能通过编码多播同 时满足所有请求。这一发现标志着缓存技术从传统的本地增益走向全局增益的新范式。
**English:** -Ali and Niesen's work first revealed the existence of global-based cache incremental benefits: even if users are independently and cic-decodable and unco cooperate, the system's total CCLC-KM is a decisive factor in performance. This gain is derived from the multi-broadcast transmission opportunities created during the placement phase, which enabled all requests to be met by coding the same when more-syming is more identical during the delivery phase, even if all users request different files. This discovery marked a new paradigm from traditional local to global-wide gains from traditional local gains.


<a id="pdf-page-33"></a>
## PDF page 33

<a id="H041"></a>
### 第二章 编码缓存问题的基础理论
**English:** Chapter 2 Basic theory of coded caching

<a id="H042"></a>
### 2.3.2 Yu 的编码方案与重要结论
**English:** 2.3.2 Yu ' coding program and key conclusions. 2.3.2 Yu ' Yu ' coding program coding and key conclusions. 2.3.2 Yu ' , and key conclusions. 2.

<a id="S154"></a>
**Original · PDF p.33:** Yu 等人同样考虑一个服务器通过共享链路连接K 个用户的系统。服务器有N 个 文件，每个文件大小为F 比特。每个用户有大小为MF 比特的缓存容量，采用非编码 放置。系统分为两个阶段：放置阶段和传输阶段。优化目标是在给定缓存容量M 下，最 小化共享链路上的传输速率R，分别针对平均传输速率（请求均匀分布）和峰值传输速 率。Yu 等人通过将用户需求划分为不同类型，利用用户需求的共性提出了一种新型缓 存方案。下面介绍Yu 等人的方案[14]：
**English:** Yu et al. also consider that a server can connect K-user systems via a shared chain link to K-user systems. The server has N files, each file size Fbit. Each user has a cache capacity of size MF bit size, with non-coded placement. The system is divided into two phases: the placement phase and the delivery phase. The opt-in goal is to optimize, at the lowest minimum transmission speed R on the minimum shared chain path, at the given cache capacity M, the transmission rate on the least minimalized share chain path. The target is R, at the lowest minimum share chain path, for average transmission rates (request even distribution) and the peak transmission rate, respectively. Yu et. al. Yu and others, by dividing user needs into different types, using the common commonality of user needs, proposes a new type of buffer storage option.

<a id="S155"></a>
**Original · PDF p.33:** ) (K 个大
**English:** (KK large k large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large)) (K large) (K large) (K large)) (K large) (K large) (K large)) (K large) (K large)) (K large) (K large)) (K large) (K large)) (K large) (K large) (K large) (K large)) (K large) (K large) (K large) (K large)) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large) (K large

<a id="S156"></a>
**Original · PDF p.33:** 缓存方案（对称批预取）：定义参数t = KM
**English:** C cache scheme (sysymsbbb pre-pres pre-pres for cache scheme): Defines the parameter t = C cache scheme (symsymbbbbbbbbb pre-pre-pre-pre-ware): Defines the parameter tt = argument = argument = .

<a id="S157"></a>
**Original · PDF p.33:** N ，假设t 为整数。每个文件i 分成
**English:** N, assuming t is the inte sum, assuming t is the inte number. Each file i of each file is divided in a filei split into a file. Each file i of i in each file is divided into a file. Each file is i in each file.

<a id="S158"></a>
**Original · PDF p.33:** t
**English:** t

<a id="S159"></a>
**Original · PDF p.33:** 小相等的子文件，标记为Wi,A，其中A 是大小为t 的用户集合。用户k 缓存所有满足 k ∈A 的子文件Wi,A。每个用户缓存容量恰好为
**English:** Little equal subfiles, marked Wi,A, A, of which A is a group of users size t-t-sized t-sized t-sized user group. User k caches all subfiles that meet k ⁇ A's subfile Wi,A, Wi, A. The cache capacity of each user cache is exactly the Wi, A. The capacity of each user cache is just the Wi, A. The user k cache capacity of each user is exactly the Wi, A. The user, A. A. Each user k capacity of each user. The user k capacity of each user is each user. The user each user. each user. each user. each user. each user. each user. each user. each user. each user. each user. each user

<a id="S160"></a>
**Original · PDF p.33:** )
**English:** )

<a id="S161"></a>
**Original · PDF p.33:** (K −1 N ·
**English:** (K −1 N ·

<a id="S162"></a>
**Original · PDF p.33:** ) = Nt · F (K
**English:** ) = Nt · F (K

<a id="S163"></a>
**Original · PDF p.33:** t −1
**English:** t −1

<a id="E020"></a>
**Equation E020 · PDF p.33 · low confidence**

**Original source text:** K F = MF (2.5)

![Original equation E020](assets/equations/E020.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S164"></a>
**Original · PDF p.33:** t
**English:** t

<a id="S165"></a>
**Original · PDF p.33:** 传输方案：给定请求向量d，记Ne(d) 为请求中不同文件的数量。选出Ne(d) 个请求不 同文件的用户作为领导者。对于每个大小为t + 1 的用户集合A，定义异或消息
**English:** Transfer scheme: Transfer Scheme: A given request vector d, bearing Ne(d) as Ne(d) is the number of different files in the request for the number of different files. Ne(d) Ne(d) is selected as the leader for each user requesting different files. For each user size T+1 size t + 1, a collection A is set of users aA defining different or message differences or messages, defining differences or messages as different or message differences. For each user size T + 1 size t + 1, each size +1 size t + 1 + 1 size t + 1 + 1 %s a collection A, defining differences or messages as a group A, defining differences or messages as different or messages. The Ne(d) user requesting different files as the leader. The user selected as leader. For each user group A, defining each user group A for each t +1, defining differencess or messages as different or message, defining differences or different or message messages or different or message as t +1 +1 + +

<a id="S166"></a>
**Original · PDF p.33:** ⊕
**English:** ⊕

<a id="E021"></a>
**Equation E021 · PDF p.33 · low confidence**

**Original source text:** Wdx,A\{x} (2.6)

![Original equation E021](assets/equations/E021.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S167"></a>
**Original · PDF p.33:** YA = x∈A
**English:** YA = x∈A

<a id="S168"></a>
**Original · PDF p.33:** )
**English:** )

<a id="S169"></a>
**Original · PDF p.33:** )
**English:** )

<a id="S170"></a>
**Original · PDF p.33:** ( K
**English:** ( K

<a id="S171"></a>
**Original · PDF p.33:** (K−Ne(d)
**English:** (K−Ne(d)

<a id="S172"></a>
**Original · PDF p.33:** 个消息。
**English:** One message. . . . .

<a id="S173"></a>
**Original · PDF p.33:** −
**English:** −

<a id="S174"></a>
**Original · PDF p.33:** 服务器只广播那些包含至少一个领导者的YA，总共广播
**English:** The server only broadcasts the YAs that include at least one leader, the YAs, which are the only YAs that are broadcast by the server and include at least one leader, and total radio broadcasts broadcast total radio broadcasting total broadcast total of broadcaster of the server broadcast only those YAs that include at least one leader, with at least one leader, and the user of at least one leader, the user of the leader, and the server only broadcast those YAs that are the only on the server that broadcast the Yas, which are the only those that include at least one leader, and that have at least one leader, with at least one leader, and that have at least one leader, the total broadcast.

<a id="S175"></a>
**Original · PDF p.33:** t+1
**English:** t+1

<a id="S176"></a>
**Original · PDF p.33:** t+1
**English:** t+1

<a id="S177"></a>
**Original · PDF p.33:** 解码过程：领导者可直接从包含自己的广播消息中解码所需子文件。对于非领导者，虽 然某些需要的消息未被直接广播，但可以通过组合其他广播消息间接获得。具体地，对 于任意大小为t + 1 的集合A，令B = A ∪U（U 为领导者集合），则
**English:** Decoding process: The decoding process: The leader can decode the subfiles required for the subfiles that the subfiles are required to decode directly from the broadcast message containing his own broadcast message. For non-leaders, while some of the required information is not broadcast directly, it can be obtained indirectly by combining other broadcast messages. Specifically, for a collection A at any size of t+1 size , the assembly A, which is B = A ⁇ A ⁇ U (U is a leader's pool), is B = A ⁇ U (the leader's pool) (U is a leader) of t+1, is a collection A, which is a collection of t + 1 , is a combination A, is a group A, is B = A ⁇ U (the leader's group of leaders) of any size t + 1, and is B =A ⁇ U (U is a leader's leader) (U is a leader' leader) is a leader) that is a leader (U) that is a leader.

<a id="S178"></a>
**Original · PDF p.33:** ⊕
**English:** ⊕

<a id="E022"></a>
**Equation E022 · PDF p.33 · low confidence**

**Original source text:** YB\V (2.7)

![Original equation E022](assets/equations/E022.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S179"></a>
**Original · PDF p.33:** YA =
**English:** YA =

<a id="E023"></a>
**Equation E023 · PDF p.33 · low confidence**

**Original source text:** V ∈VF \{U}

![Original equation E023](assets/equations/E023.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S180"></a>
**Original · PDF p.33:** 其中VF 是B 中每个请求文件恰好由一个用户代表的子集族。由于右边所有消息都包含 领导者，因此都被广播，非领导者可以计算出YA，进而解码所需子文件。下面给出一 个应用实例：
**English:** VF is the sub-group of B 's request files that each request file in B is represented by a user. Since all messages on the right contain leaders, all messages are broadcast and all messages on the right side contain leaders, and are broadcast, non-leaders can calculate YA and decode the sub-files required for YA and then decode the subfile. Here is an example of an application: the following gives an application example: the sub files required for the YaA to calculate the YA and decode the subfile. Here is an application example: The following gives an application example: The application example: Here: Here gives a given below: Here gives a given example of an application example: Here: Here: Here gives a given here: Here: Here: Here: Here: Here gives a given one example of the application example: the application example: the application example that you': Here: Here gives a Here

<a id="S181"></a>
**Original · PDF p.33:** 例2.3.2. 考虑一个具有6 个用户、3 个文件（记为A, B, C）的系统，每个用户缓存容量 为1 个文件（即M = 1）。此时参数t = KM
**English:** Example 2.3.2. Consider a system with 6 users and 3 files (re A, B, C) with 6 users and 3 files (re A, B, C) each user with a cache capacity of 1 file (i. M = 1), each user crec cache capacity of 1 file (i. M = 1), considering a system with 6 users and 3 files (re A, B, C) with a 6 users and 3 files (re A, B, C) with a cache capacity of 1 file (i. M = 1). At this time the parameter t = = 1 at this parameter t = = 1 = 1 = 1 for this parameter t = parameter = = KM = 1 = 1 at this time t = parameter = = 1 = = 1 = 1.

<a id="E024"></a>
**Equation E024 · PDF p.33 · low confidence**

**Original source text:** N = 6×1

![Original equation E024](assets/equations/E024.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S182"></a>
**Original · PDF p.33:** 3 = 2。
**English:** 3 = 2。

<a id="S183"></a>
**Original · PDF p.33:** (6
**English:** (6

<a id="S184"></a>
**Original · PDF p.33:** 放置阶段：每个文件分成
**English:** Placement phase: each document is divided into each document and each document is divided into each document.

<a id="S185"></a>
**Original · PDF p.33:** = 15 个子文件。以文件A 为例，其子文件标记为
**English:** = 15 subfiles = 15 subfiles. For example, in file A, for example, the subfile is marked with a subfile marked as = 15 subfiles. The subfile is marked as a subfile with a subfile marked as a subfile. For example, in file A, the example is given as file A. = the sub file is the sub file.

<a id="H043"></a>
### 2 )
**English:** 2 )

<a id="S186"></a>
**Original · PDF p.33:** A{1,2}, A{1,3}, . . . , A{5,6}，每个二元子集对应一个子文件。用户1 缓存所有包含用户1 的 子文件，即A{1,2}, A{1,3}, A{1,4}, A{1,5}, A{1,6}（以及文件B、C 中对应的子文件），总共缓 存3 × 5 = 15 个子文件，恰好等于1 个文件的大小。 传输阶段：考虑一个请求场景，用户1 和2 请求文件A，用户3 和4 请求文件B，用 户5 和6 请求文件C。即每个文件被2 个用户请求，不同文件数Ne(d) = 3。选出领导
**English:** A{1,2}, A{1,2,2, A{1,2, A{1,1,2,3,}, .., A{1,, {1,,2,3, .., A{5,5,6}, each bin subset of two subsets corresponds to a subfile. User 1 Caches all sub-files containing user 1 for each sub-file. Transfer stage: Consider a request scene, Users 1 and 2 requesting files A, Users 3 and 4 requests documents A, Users 3 and 4 requests files B, requests files C with households 5 and 6 requests. Each document is requested by 2 users, with different files number of Ne(d) = 3.


<a id="pdf-page-34"></a>
## PDF page 34

<a id="S187"></a>
**Original · PDF p.34:** 者为用户1、3、5。对于每个大小为t + 1 = 3 的用户集合A，如果包含至少一个领导者， 则广播异或消息YA。例如：
**English:** , , , 1, 3, 5, or user 1, 3, 5. For each user collection A of each size t + 1 = 3 , for each user collection A, if containing at least one leader, the broadcast is different or the message YA is news or message YA. For example: e. e. e. e. e. for example: for example: for each user collection A with a t + + 1 = 3 size = 3. For each user collection of t + 1 = 3 = t = 3 , if contains at least one leader, the broadcast is different or the message YA. For example: for example: for example: for example: for example: for example: ⁇ + 1 = = 3 = 3, for each user collection A, for each user collection of a user of t + 1 = 3 , for each size t + 1 user group A, for which there is at least one leader. For example: for at least one leader, for example: for a different broadcast or message YA. For example: for a message YA. For example: e. For example:

<a id="E025"></a>
**Equation E025 · PDF p.34 · low confidence**

**Original source text:** Y{1,2,3} = B{1,2} ⊕A{1,3} ⊕A{2,3}

![Original equation E025](assets/equations/E025.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E026"></a>
**Equation E026 · PDF p.34 · low confidence**

**Original source text:** Y{1,4,6} = C{1,4} ⊕B{1,6} ⊕A{4,6}

![Original equation E026](assets/equations/E026.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S188"></a>
**Original · PDF p.34:** ...
**English:** ...

<a id="S189"></a>
**Original · PDF p.34:** (6 (3
**English:** (6 (3

<a id="S190"></a>
**Original · PDF p.34:** 总共广播
**English:** Total broadcast total

<a id="S191"></a>
**Original · PDF p.34:** − = 20 −1 = 19 个消息，省略了不包含任何领导者的消息Y{2,4,6}。
**English:** ⁇ 20−1 = 20 − 20 − 1 = 19 messages omitted from the message that did not contain any leader Y{2,4,6}.

<a id="H044"></a>
### 3 )
**English:** 3 )

<a id="H045"></a>
### 3 )
**English:** 3 )

<a id="S192"></a>
**Original · PDF p.34:** 解码时，领导者用户1 需要子文件A{2,3}, A{2,4}, A{2,5}, A{2,6}, A{3,4}, A{3,5}, A{3,6}, A{4,5}, A{4,6}, A{5,6}。其中A{2,3} 可以从Y{1,2,3} 解码，A{2,4} 可以从Y{1,2,4} 解码，依此类推。 非领导者用户2 需要子文件A{1,3}, A{1,4}, A{1,5}, A{1,6}, A{3,4}, A{3,5}, A{3,6}, A{4,5}, A{4,6}, A{5,6}。大部分子文件可以从包含用户2 的广播消息中直接解码，但A{4,6} 无法直接从广 播中获得，因为Y{2,4,6} 未被广播。然而，用户2 可以通过组合其他广播消息间接得到：
**English:** When decoding, leader user 1 needs sub-files A{2, 3, 3, 2, 4, 4,, A{2, 2, 2, 4,, A{2, 2, 5, 5, 5, 2, 2, 6, 6,, A{3, 4, 4, A{3, 4, 3, 3, 3, 3, 5, 3, 3, 3, 3, 6, 6, 6, 6, 6, and A{4, 5, A{4, 5, 5, 5, 5, 5, 6, 6, and A{2,3} from Y{1,2, 2, 3,} from

<a id="E027"></a>
**Equation E027 · PDF p.34 · low confidence**

**Original source text:** Y{1,4,6} ⊕Y{1,4,5} ⊕Y{1,3,6} ⊕Y{1,3,5} = A{4,6} ⊕A{4,5} ⊕A{3,6} ⊕A{3,5}.

![Original equation E027](assets/equations/E027.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S193"></a>
**Original · PDF p.34:** 由于A{4,5}, A{3,6}, A{3,5} 都可以从其他广播消息中解码，用户2 可以解出A{4,6}。 所有用户最终都能恢复请求文件，而传输速率低于需要广播所有20 个消息的传统方案。
**English:** Since A{4,5}, A{3,6}, A{3,3,6}, A{3,5,5} can be decoded from other broadcast messages, and user 2 can decode from other broadcast messages, and user 2 can decode A{4,6}. All users can eventually resume requesting files, and all users can eventually resume requesting files, while the rate of transmission is less than the traditional programme that requires all 20 messages to broadcast.

<a id="S194"></a>
**Original · PDF p.34:** 下面介绍Yu 等人根据所提方案推导出的重要结论：
**English:** The following is a summary of the key conclusions derived by Yu et al. and Yu et al., based on the proposed programme of proposed options: The following are the following key findings: The key conclusions derived from the proposed programme are presented below: Yu et al. et others, based on the proposed programme of proposed options:

<a id="S195"></a>
**Original · PDF p.34:** 命题2.3.1 (中心化缓存的最优平均传输速率). 对于中心化缓存，当t ∈{0, 1, . . . , K} 时， 最小平均传输速率为
**English:** Q 2.3.1 (minim optimal average transmission rate for centralized cache) For centralization cache, for centralization caches, the minimum average transmission rate for t ⁇ ⁇ {0,1, 1, ............, K}, K}, for t ⁇ ⁇ ⁇ {0, 1,............, K}, for t ⁇ ⁇ ⁇ ⁇ ⁇ {0, 1, .................., K}, for t ⁇ ⁇ ⁇ , K}, for ker centralization cache, the minimum average transmission rate for t ⁇ ⁇ ⁇ {0, 1, , K}, for t ⁇ ⁇ , K}, the minimum average transmission rate of velocity = minimum average transmission rate for t ⁇ ⁇ ⁇ , K} , for t ⁇ ⁇ , K} ⁇ , for cent centralization cache, for cent centralation cache, for cent central . central = minimum average transmission rate of = minimum average transmission rate for t = = t = t

<a id="S196"></a>
**Original · PDF p.34:** ]
**English:** ]

<a id="S197"></a>
**Original · PDF p.34:** )
**English:** )

<a id="S198"></a>
**Original · PDF p.34:** )
**English:** )

<a id="S199"></a>
**Original · PDF p.34:** [( K
**English:** [( K

<a id="S200"></a>
**Original · PDF p.34:** (K−Ne(d) − t+1
**English:** (K−Ne(d) − t+1

<a id="S201"></a>
**Original · PDF p.34:** t+1 )
**English:** t+1 )

<a id="S202"></a>
**Original · PDF p.34:** R∗
**English:** R∗

<a id="E028"></a>
**Equation E028 · PDF p.34 · low confidence**

**Original source text:** (2.8)

![Original equation E028](assets/equations/E028.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S203"></a>
**Original · PDF p.34:** avg = Ed
**English:** avg = Ed

<a id="S204"></a>
**Original · PDF p.34:** (K t
**English:** (K t

<a id="S205"></a>
**Original · PDF p.34:** 其中Ne(d) 是请求向量d 中不同文件的数量。对于非整数t，取这些点的下凸包络。该 速率由上述对称批预取方案达到，且是最优的。
**English:** Among these, Ne(d) is the number of different files in the request vector d. For non-inte t, take the bottom contt these points in the lower cont encms of the lower cont encms. For non-inte t, the rate is obtained from the symsysysymsy pre-b advance pre-take program mentioned above and is the best and most excellent.

<a id="S206"></a>
**Original · PDF p.34:** 命题2.3.2 (中心化缓存的最优峰值传输速率). 对于中心化缓存，当t ∈{0, 1, . . . , K} 时， 最小峰值传输速率为
**English:** Q Question 2.3.3.2 (Mat maximum transmission rate for centralization cache) For centralization cache, for centralization caches, the lowest maximum transmission rate for minimum peak transmission rate for t ⁇ ⁇ {0, 1, 1, ..............., K}, K}, for t ⁇ ⁇ ⁇ {0, 1, ... ... ... ..., K}, for centralization caches, the lowest peak transmission rate for t ⁇ ⁇ ⁇ {0, 1, ...... ... ..., K}, K}, is the lowest peak transmission rate for t ⁇ ⁇ , K}, for t ⁇ {0, 1, ............ ..., K}, K} for cent centralization cache, for cent centralization cache, the lowest vert transmission rate for < < velocity t ⁇ {0, 1, 1,... ..., ...., K ⁇ , K} , K} , K} , K} , for t

<a id="S207"></a>
**Original · PDF p.34:** )
**English:** )

<a id="S208"></a>
**Original · PDF p.34:** )
**English:** )

<a id="S209"></a>
**Original · PDF p.34:** ( K
**English:** ( K

<a id="E029"></a>
**Equation E029 · PDF p.34 · low confidence**

**Original source text:** (K−min{K,N}

![Original equation E029](assets/equations/E029.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S210"></a>
**Original · PDF p.34:** − t+1
**English:** − t+1

<a id="S211"></a>
**Original · PDF p.34:** t+1
**English:** t+1

<a id="S212"></a>
**Original · PDF p.34:** R∗
**English:** R∗

<a id="E030"></a>
**Equation E030 · PDF p.34 · low confidence**

**Original source text:** ) (2.9)

![Original equation E030](assets/equations/E030.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S213"></a>
**Original · PDF p.34:** peak =
**English:** peak =

<a id="S214"></a>
**Original · PDF p.34:** (K t
**English:** (K t

<a id="S215"></a>
**Original · PDF p.34:** 对于非整数t，取这些点的下凸包络。
**English:** For non-inte t of non-inte t, take the lower cond the lower cont these points. Take the lower cond these points.

<a id="S216"></a>
**Original · PDF p.34:** 命题2.3.3 (去中心化缓存的最优速率). 在去中心化缓存中，每个用户独立随机缓存每个 文件中的M
**English:** Title 2.3.3.3 (mini advantage rate of decentralization cache) . In decentralization cache, each user independently and randomly and independently, in a decentralization cache, caches the in each file independently and randomly caches MM in each file separately and at random each user separately and at random each single random cache of each user separately and each file in the decentralization cache. Qal 2.3.3 (mini advantage rate of the maximum advantage rate of decentralization cache). . . Qal on Q question 2.3.3 (to the de cent for de central

<a id="S217"></a>
**Original · PDF p.34:** N F 比特。可达的最优平均传输速率与峰值传输速率分别为
**English:** The best available average optimal average and maximum transmission rate is the best available average transmission rate for the average transmission rate at the best available average and the peak transmission rate at the peak and the peak rate of transmission rate at the peak and the peak rate of transmission rate, respectively, respectively. The maximum available average transmission rate is the same for the best available transmission rate and the peak rate of transmission rate for the peak rate and the peak rate of transmission rate, respectively, respectively, respectively, respectively. The rate of the peak transmission rate and the peak rate of transmission rate, respectively, respectively, is the rate of the peak rate of transmission rate, respectively, respectively, respectively, at the maximum average and peak rate of transmission rate, respectively, respectively, at the maximum rate of transmission rate, respectively, respectively, at the maximum average and prevailing rate of transmission, respectively, respectively, and the peak rate of transmission rate, respectively, respectively, at the peak rate of transmission rate, respectively at the peak rate of transmission, respectively at the rate of transmission, respectively, respectively, and at rate of transmission, at the rate of transmission, at rate of transmission,

<a id="S218"></a>
**Original · PDF p.34:** [
**English:** [

<a id="S219"></a>
**Original · PDF p.34:** (
**English:** (

<a id="S220"></a>
**Original · PDF p.34:** )Ne(d))]
**English:** )Ne(d))]

<a id="S221"></a>
**Original · PDF p.34:** N −M
**English:** N −M

<a id="S222"></a>
**Original · PDF p.34:** 1 − (N −M
**English:** 1 − (N −M

<a id="E031"></a>
**Equation E031 · PDF p.34 · low confidence**

**Original source text:** (2.10)

![Original equation E031](assets/equations/E031.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S223"></a>
**Original · PDF p.34:** Ravg = Ed
**English:** Ravg = Ed

<a id="S224"></a>
**Original · PDF p.34:** M
**English:** M

<a id="S225"></a>
**Original · PDF p.34:** N
**English:** N


<a id="pdf-page-35"></a>
## PDF page 35

<a id="H046"></a>
### 第二章 编码缓存问题的基础理论
**English:** Chapter 2 Basic theory of coded caching

<a id="S226"></a>
**Original · PDF p.35:** (
**English:** (

<a id="E032"></a>
**Equation E032 · PDF p.35 · low confidence**

**Original source text:** )min{N,K})

![Original equation E032](assets/equations/E032.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S227"></a>
**Original · PDF p.35:** 1 − (N −M
**English:** 1 − (N −M

<a id="E033"></a>
**Equation E033 · PDF p.35 · low confidence**

**Original source text:** (2.11)

![Original equation E033](assets/equations/E033.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S228"></a>
**Original · PDF p.35:** Rpeak = N −M
**English:** Rpeak = N −M

<a id="S229"></a>
**Original · PDF p.35:** M
**English:** M

<a id="S230"></a>
**Original · PDF p.35:** N
**English:** N

<a id="S231"></a>
**Original · PDF p.35:** 上述速率对所有K 可同时达到，且均为最优。
**English:** The above rates are available to all K at all K simultaneously and are best and optimal.

<a id="S232"></a>
**Original · PDF p.35:** 命题2.3.4 (通用最优性). Yu 等人的对称批预取方案对所有可能的请求分布同时最优，即 同一缓存方案可以同时最小化所有请求类型下的平均传输速率与峰值传输速率。
**English:** Ars. 2.3.4 (general best-generic best). Yu et al. Yu et al. ' s symsysy batch pre-pri pre-rau et al. Yu et al. ' s symsysymb pre-sayms pre-syms pre-syms pre-syms to optimize distribution of all possible requests at the same optimal and optimal distribution of all possible requests, i.e., that the same caches option can minimize the average transmission rate at the same average transmission rate at all request types at the same time, and the peak transmission rate at the peak transmission rate.

<a id="S233"></a>
**Original · PDF p.35:** 命题2.3.5 (与Maddah-Ali 与Niesen 方案的比较). Yu 等人的方案严格优于Maddah-Ali 与 Niesen 的方案。例如当N = 30, K = 30, t = 1 时，Yu 等人方案的平均传输速率为12.67， 而Maddah-Ali 与Niesen 方案为14.12。
**English:** Question 2.3.5 (comp with -Ali and Niesen programmes). Yu et al. Yu et al. programs are more strictly superior to -Ali and Niesen programs than -Ali and Niesen programs. For example, when N= 30, K = 30, t = 1 N= 30, = 1, Yu et al. programmes have an average transmission rate of 12.67 per cent for Yu et al. programmes, compared with -Ali and Niesen programmes of 14.12 for -Ali and Niesen programmes, for example, the average transmission rate was 12.67 for Yu et al. programmes, while -Ali and Niesen programmes of 14.12.

<a id="H047"></a>
### 2.4 基于计算机辅助的编码缓存问题的研究方法
**English:** 2.4 基于计算机辅助的编码缓存问题的Research methods

<a id="S234"></a>
**Original · PDF p.35:** Tian 在文献[25] 中提出了一种计算机辅助的研究方法，用于探索缓存网络中的基 本性能极限，即存储-速率权衡。与传统纯手工推导信息论界限的方法不同，Tian 通过 线性规划结合对称性约简，对缓存问题的外部界进行系统性计算，并基于计算结果提出 可证明的假设、逆向构造编码方案，甚至证明某些情况下线性码的不可行性。 系统模型与前面两节完全一致，因此不再重复介绍。根据Yeung 在文献[24] 中介绍 的熵空间理论，一般的编码缓存系统满足以下信息论约束。缓存和发送消息是文件的确 定性函数：
**English:** Tian, in his literature , proposed a computer-assisted research method to explore underlying intor-rate limits of performance in the cache network, the storage-rate trade-rate trade-off. Unlike the traditional pure manual inference information theory boundary approach, Tian, which uses linear planning in conjunction with symmetric symmet together with a simplified symmet symmetry, systematically calculates the external dimension of the cache problem by means of linear planning, systematically calculating the external boundary through a combination of linear planning, and, based on the results of the calculations, presents a proven scenario, reverse-con-construct coding programme, or even proof of the infe the non-feapracticability of linear codes in certain cases. The system model is fully consistent with the first two sections, so it is not repeated. According to Yeung, the entron spatial theory presented in the literature , the general code cache system meets the following informational constraints.

<a id="E034"></a>
**Equation E034 · PDF p.35 · low confidence**

**Original source text:** H(Zk|W1, . . . , WN) = 0, k = 1, 2, . . . , K (2.12)

![Original equation E034](assets/equations/E034.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E035"></a>
**Equation E035 · PDF p.35 · low confidence**

**Original source text:** H(Xd1,...,dK|W1, . . . , WN) = 0, dk ∈{1, 2, . . . , N} (2.13)

![Original equation E035](assets/equations/E035.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S235"></a>
**Original · PDF p.35:** 用户可解码约束为：
**English:** Use user decoding limit is: :: ::: user decoding limit to::::

<a id="E036"></a>
**Equation E036 · PDF p.35 · low confidence**

**Original source text:** H(Wdk|Zk, Xd1,...,dK) = 0 (2.14)

![Original equation E036](assets/equations/E036.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S236"></a>
**Original · PDF p.35:** 容量约束为：
**English:** Capacity-bound capacity is bound to: The capacity bound is:

<a id="E037"></a>
**Equation E037 · PDF p.35 · low confidence**

**Original source text:** M ≥H(Zi), i ∈{1, 2, . . . , K} (2.15)

![Original equation E037](assets/equations/E037.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E038"></a>
**Equation E038 · PDF p.35 · low confidence**

**Original source text:** R ≥H(Xd1,...,dK), dk ∈{1, 2, . . . , N} (2.16)

![Original equation E038](assets/equations/E038.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S237"></a>
**Original · PDF p.35:** Tian 的核心方法是将信息论问题转化为线性规划问题。变量为所有随机变量的联合 熵，共2N+K+NK −1 个。约束包括基本不等式（熵的非负性、单调性、子模性）和问题特 有的确定性约束与解码约束。然而，变量数量随N +K +N K 呈双重指数增长，直接求解 不可行。为此，Tian 形式化定义了两类对称性：用户索引对称性（user-index symmetry）， 即对用户索引集合{1, . . . , K} 施加任意置换后，系统中各随机变量子集的联合熵保持不 变；以及文件索引对称性（file-index symmetry），即对文件索引集合{1, . . . , N} 施加任 意置换后，联合熵同样保持不变。
**English:** The central approach of Tian is to transform information theory issues into linear planning issues. The variables are all random variables combined ameriums of 2N+K+K+NK −1 −1 total 2N+K+NK −1 of 2N+NK −1 −1 – all of the random variables. The constraints include basic variable variants (non-neosub-no-no-ne-no-no-ne-no-no-no-no-no-de-decoat) and problem-specific deter-determinative bindings and decoding constraints. However, the number of variables increases with the N+K+N+NK K, with double index growth and direct resolution. To this end, Tian formalization defines two types of symymonymism: the user index is symmetry, i. . . . . . . . . . N} application of the modifier {1, . . . . . . . . . . . . . . . .


<a id="pdf-page-36"></a>
## PDF page 36

<a id="S238"></a>
**Original · PDF p.36:** Tian 证明了对任意缓存编码方案，均存在具有相同或更优性能的对称方案，从而可 将具有相同结构的熵变量合并为等价类，大幅降低线性规划规模至可计算水平。求解线 性规划得到最优值后，通过对偶变量提取关键的不等式组合，这些对偶系数可转化为人 工可读的信息论不等式证明。当问题规模过大无法完整求解时，只考虑部分随机变量子 集（例如只包括部分请求模式），仍然可以得到有意义的外边界。 对于两用户情形（K = 2），论文给出了完整刻画。对于(N, K) = (3, 2) 和(4, 2)，只 有一个非平凡角点（即最优存储-速率权衡折线在两端点之间唯一的内部折点）(M, R) = (N/2, 1/2)。对于N ≥3，最优权衡满足：
**English:** Tian has demonstrated that there are symmys with the same or better-or-opt properties for any cache code options, and that there are symms with the same or better-symms for which the same structure of encolium variables can be combined into the equivalent price class, which significantly reduces the size of line planning to a compableable level. After the optimal value of the solver line is obtained, the exact line planning can be translated into a key variable combination of these acgons that can be converted to human-readable information theory with the extraction of these coefficients, which can be demonstrated in a variety of different ways. When the problem is too large to be solved fully complete, only some of the random variable sub-variors (e.g., only part of the request pattern) may still be considered, and meaningful outside boundaries can still be obtained. For the two user situations (K = 2), the paper has been thoroughly spelled. For (N, K) = (3), 2) and (4, 2), only one of the most balanced: N. 63 . The best trade is satisfied only a point (i the single internal

<a id="E039"></a>
**Equation E039 · PDF p.36 · low confidence**

**Original source text:** 3M + NR ≥2N, M + NR ≥N. (2.17)

![Original equation E039](assets/equations/E039.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S239"></a>
**Original · PDF p.36:** 上述假设首先基于线性规划的计算结果提出，再通过手工推导完成证明。 对于两文件情形（N = 2），论文给出了局部刻画。随着用户数K 增加，角点数量 增加。在高缓存区，Maddah-Ali 与Niesen 方案最优；在低缓存区，Chen 等人方案最优。
**English:** The above assumptions are first based on the calculations of linear planning and are based on the results of linear planning, and are supported by manual de-proded and then validated by manual simulations. For two document scenarios ( ), the papers give a partial capscing. As the number of users K increases, the number of corner points increases as the number of users K increases, the number of corner points increases. In high-buffer areas, the -Ali and Niesen programmes are the best in high-buffer areas, and in low-buretage areas, Chen et al. are the best in the case of Chen et al.

<a id="S240"></a>
**Original · PDF p.36:** )
**English:** )

<a id="S241"></a>
**Original · PDF p.36:** )
**English:** )

<a id="S242"></a>
**Original · PDF p.36:** 对于K ≥4，前两个角点为： (2(K −1)
**English:** For K ⁇ 4, the first two at the following (2(2(K−1) 2 k 10-1) for K ⁇ 4 are: (2(2(K2-K 10-1)-2 k 10-1)

<a id="S243"></a>
**Original · PDF p.36:** (2(K −2) ,
**English:** (2(K −2) ,

<a id="E040"></a>
**Equation E040 · PDF p.36 · low confidence**

**Original source text:** . (2.18)

![Original equation E040](assets/equations/E040.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S244"></a>
**Original · PDF p.36:** K , 1
**English:** K , 1

<a id="S245"></a>
**Original · PDF p.36:** K
**English:** K

<a id="S246"></a>
**Original · PDF p.36:** K , 2 K −1
**English:** K , 2 K −1

<a id="S247"></a>
**Original · PDF p.36:** 任何可行点满足：
**English:** Any feasible point of satisfaction: any feasible point of satisfaction: any feasible point of satisfaction: meets: any feasible point of satisfaction: meets: any feasible point of satisfaction: any feasible point of satisfaction: meets: any feasible point of satisfaction: any feasible point of satisfaction: any feasible point of satisfaction: meets: any feasible point of satisfaction: any feasible point of satisfaction: any feasible point of satisfaction: any feasible point of satisfaction meets: any feasible point of satisfaction: any feasible point of satisfaction: any feasible point of satisfaction: any feasible point of satisfaction: any feasible point of achievement meets: any feasible point of satisfaction: any feasible point of achievement meets: any feasible point of achievement meets any of the point of satisfaction: any feasible point of achievement meets: any feasible point of achievement: any feasible point of achievement meets: any feasible point of any of the point of achievement meets: any feasible point of achievement: any feasible point of achievement meets: any feasible point of any the point of achievement meets: any feasible point of any of the practicable point of the practicable: meets: any feasible point of the practicable point of the; meets: meets: any

<a id="E041"></a>
**Equation E041 · PDF p.36 · low confidence**

**Original source text:** K(K + 1)M + 2(K −1)KR ≥2(K −1)(K + 2). (2.19)

![Original equation E041](assets/equations/E041.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S248"></a>
**Original · PDF p.36:** Tian 还展示了如何从线性规划解逆向构造编码方案。对于(N, K) = (2, 4) 的角点 ( 2 ，线性规划解提供了稳定的联合熵值。从这些熵值推断结构：每个用户缓存3 个 3, 1 ) 单位来自每个文件的信息；任意两个用户共同缓存5 个单位；任意三个用户共同缓存全 部6 个单位；传输消息中不同文件的信息不混合。基于这些线索构造出新的编码方案， 并推广到N ≤K 的一般情形。 另一方面，Tian 还证明了线性码在某些情况下的不可行性。对于(N, K) = (3, 3) 的 角点( 2 3, 4 3)，线性规划解显示每个用户缓存2m 个线性组合，传输消息应为4m 个单位。 通过矩阵秩分析，证明任何线性码都无法达到该点，表明该点需要非线性编码。假设每 个文件有3m 个符号，用户k 存储的线性组合形式为：
**English:** Tian also shows how to de-reverse-to-concod coding options from linear planning. For (N, K) = (2, 4) angle points (2, linear planning solutions provide stable combined alfalox values (2, linear planning solutions). The entroponal value inference structure from these arc values: information from each file from 3, 1 units per user cache; 5 units from each file from any two users together; 5 units from any two users together; 5 units from any two users jointly; 5 units from any two users jointly; 6 units from the whole department 6 units from any three users jointly; information from different files in the transmission message is not mixed; new code options are constructed based on these threads and disseminated to the general situation of N ⁇ K; Tian also demonstrated that line code numbers are not feasible in certain cases. For N, K = (3, 3) corner points (2, 3, 3), linear planning solutions show that each user cache 2m linear combinations are: 4 m units of linear messages. The message is stored in 3 m-m configurations. The message is a combination of linears: 4 m. The message

<a id="S249"></a>
**Original · PDF p.36:** 
**English:** 

<a id="S250"></a>
**Original · PDF p.36:** 
**English:** 

<a id="S251"></a>
**Original · PDF p.36:** Vk ·
**English:** Vk ·

<a id="E042"></a>
**Equation E042 · PDF p.36 · low confidence**

**Original source text:** , (2.20)

![Original equation E042](assets/equations/E042.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S252"></a>
**Original · PDF p.36:** 
**English:** 

<a id="E043"></a>
**Equation E043 · PDF p.36 · low confidence**

**Original source text:** W1,[(k−1)m+1:km] W2,[(k−1)m+1:km] W3,[(k−1)m+1:km]

![Original equation E043](assets/equations/E043.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S253"></a>
**Original · PDF p.36:** 其中Vk 是2m × 3m 矩阵。传输消息形式为：
**English:** Vk of which Vk is 2m x 3m matrix of 2m x 3m matrix. The transmission message is in the form of a message: The transmission message is in the form of:::::: The convey message in the form:::: The convey message is in the form::::::: The convey message is:

<a id="S254"></a>
**Original · PDF p.36:** 
**English:** 

<a id="S255"></a>
**Original · PDF p.36:** 
**English:** 

<a id="S256"></a>
**Original · PDF p.36:** G ·
**English:** G ·

<a id="E044"></a>
**Equation E044 · PDF p.36 · low confidence**

**Original source text:** , (2.21)

![Original equation E044](assets/equations/E044.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S257"></a>
**Original · PDF p.36:** 
**English:** 

<a id="E045"></a>
**Equation E045 · PDF p.36 · low confidence**

**Original source text:** W1,[1:3m] W2,[1:3m] W3,[1:3m]

![Original equation E045](assets/equations/E045.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S258"></a>
**Original · PDF p.36:** 其中G 是4m × 9m 矩阵。解码要求对Vk 和G 的组合矩阵施加列秩约束，但可以证明 G 的秩不超过3m，与H(X1,2,3) = 4m 矛盾。
**English:** G is 4m x 9m matrix of which G is 4m x 9m matrix. Decoding requires that the decoding requires column constraints on the combination matrix arrays of Vk and G for Vk and G, but it can be shown that G has a tungon of not more than 3 m but does not exceed 3 m, in contradiction with H(X1, 2, 3, 3) (X1, 2, 3)=4m. = 4m.


<a id="pdf-page-37"></a>
## PDF page 37

<a id="H048"></a>
### 第二章 编码缓存问题的基础理论
**English:** Chapter 2 Basic theory of coded caching

<a id="H049"></a>
### 2.5 完全异构下的编码缓存——两文件两用户情形的精确容量
**English:** 2.5 完全异构下的编码缓存——two files and two users情形的精确容量

<a id="S259"></a>
**Original · PDF p.37:** Chang 等人在文献[31] 中采用了一种微观研究方法，对缓存问题中最基础但最一般 化的设定进行了精确刻画。论文突破了传统缓存研究中的同质化假设，首次在最一般的 完全异构设定下研究问题：文件大小异构（F1, F2 可任意），缓存容量异构（M1, M2 可 任意），用户请求分布异构（p⃗d 可为任意联合分布，用户间可独立也可相关），分析目标 为平均传输速率而非峰值传输速率。以下将重点介绍该文在方法论上的几个核心贡献。
**English:** Chang et al., in the literature , used a micro-research method in , which accurately carms the most basic but generalised settings of the cache problem, using a precise illustration of the most basic but generalised settings of the cache problem. The paper broke the homisation assumption in traditional cache studies, and first examined the question under the most general total isomer setup, for the first time under the most general total isomer settings. The paper broke out the homogenization assumption in traditional cache studies, and for the first time under the most general complete isomer settings: document size and isomer (F1, F2 arbitrary), buffer capacity issiomer (M1, M2 arbitrary), user requests distribution of isomers (p ⁇ d can be distributed arbitrarily combined, independently and separately between users) and analyses targets for average transmission rates rather than peak transmission rates. The following highlights some of the core contributions of the text in methodological theory.

<a id="H050"></a>
### 2.5.1 将多请求模式下的速率权衡问题转化为多面体刻画问题
**English:** 2.5.1 Conversion of the issue of the rate trade-rate trade-off under the multi-request model into a multi-faced body carcecting problem into a multi-face carcectecting problem in the translation of the issue of the rate-rate trade-off under the multi-request model into a multi-request model in the multi-request model into a multi-faced body carcing problem in a multi-faceted body carcing problem.

<a id="S260"></a>
**Original · PDF p.37:** PRCR（Per-Request Capacity Region，每请求容量区域）是该方案最核心的概念创 新。传统缓存研究通常只关注单一的性能指标（如平均传输速率或峰值传输速率），但 Chang 等人意识到：要真正理解异构缓存系统的最优性能，必须同时考虑所有可能的请 求模式下的传输速率。 对于N = 2 文件K = 2 用户的系统，共有4 种可能的请求模式：
**English:** Traditional buffer studies usually focus on a single performance indicator (e.g. average transmission rate or peak transmission rate), but Chang et. al. realized that to truly understand the best performance of the Isi isthos-cachec buffer system, it is important to consider the transmission rate under all possible request modes at the same time. For N = 2 file K = 2 user systems, there are four possible request modes: 4 for 4 possible request modes: 4 for N = 2 file K = 2 user systems: 4 for 4 possible request mode: 4 for 4 possible request mode: 4 for 4 possible request mode: for 4 applications for N = 2 file K = 2 user systems for N = 2 file K = 2 user systems. For 4 possible request mode: 4 for 4 possible request mode for 4 requests for 4 possible request mode for 4 applications for a system of N = 2 file K = 2 user systems for 2 file K = 2 user systems, 4 total 4 possible request mode: 4 possible request mode for 4 possible request mode: 4 for 4 systems for N

<a id="S261"></a>
**Original · PDF p.37:** • d = (1, 1)：两个用户都请求文件1
**English:** • d = (1, 1) = (1, 1) d=(1): both users requested document 1 for file 1 for both users and both users requested document 1 for file 1 for both users requested document 1 for both two users for both requests for file 1 for both each request for file 1 for both users for both each request for file 1 for both each request for file for both two users for both each of both users for both each request for file 1 for file for both each of both users for both each request for file 1 for file for both each of both users for both each request for file 1 for both each user request for file 1 each request for

<a id="S262"></a>
**Original · PDF p.37:** • d = (1, 2)：用户1 请求文件1，用户2 请求文件2
**English:** • d = (1, 2) = (1, 2): User 1 requests file 1 for file 1 and User 2 requests file 2 for file 2; user 2 requests file 2 request

<a id="S263"></a>
**Original · PDF p.37:** • d = (2, 1)：用户1 请求文件2，用户2 请求文件1
**English:** • d = (2, 1): User 1 requests file 2 for file 2 and user 2 requests file 1 for file 1 2; user 2 requests file 1 for file 1 2; user 2 requests file 1 for file 1 2; user 2 requests file 1 request for file 1 (2, 1 2): user 1 request file 2 request file 1

<a id="S264"></a>
**Original · PDF p.37:** • d = (2, 2)：两个用户都请求文件2
**English:** • d = (2, 2) = (2, 2): both users request documents for document 2 and both users request documents for both two users for document 2 and for both users for both two users for both requests for documents 2 and 2 for both users for both requests for documents 2 and for both users for both requests for documents 2 and for both users for both requests for documents for both two users for both documents for both requests for documents 2 for both users for both documents for both two users for both requests for both documents for both two users for both documents 2 for both each request for both users for documents for both each request for both each of both users for both each request for both each of both users for both documents for the documents 2 file 2 for each user request for both each

<a id="S265"></a>
**Original · PDF p.37:** PRCR 定义为所有可达的4 维速率向量R = (R(1,1), R(1,2), R(2,1), R(2,2)) 的闭包（即 包含所有可达速率向量的最小凸集）。这一框架的优势在于：
**English:** PRCR is defined as the closed package (i. e. the smallest cont its minimum contrebt of all accessible 4-dimensional vector vectors) of all accessible 4-dimensional vector R = (R(1.1), R(1, 2), R(1, 2), R(2, 1)), R(2(2, 1), R(2, R(2.2), R(2.2, 2))) closed packages (i. e. the minimum contrebaws containing the smallest conttrebaws of all a attainable vector vectors). The advantage of this framework is that: the advantage of this framework is that: the framework is: the: the smallest contt of the smallest conts containing all a reachable rate vector vectors.

<a id="S266"></a>
**Original · PDF p.37:** • 统一性：一旦获得了PRCR 的完整刻画，任何关于速率的凸目标函数（如平均传 输速率、加权和速率、峰值传输速率等）都可以通过在该多面体上求解线性规划 得到最优值。这意味着PRCR 是比传统容量概念更基础、信息量更丰富的性能指 标。
**English:** • Unity: Once a full PRCR drawing is obtained, any cond objective function for speeds (e.g. average transmission, transport rate, weight and rate, speed of weight and speed, peak rate of transmission, etc.) can obtain the best value by working on the multi-faced polyc surface to solve linear planning. This means that the PRCR is a performance indicator for performance that is more basic than traditional capacity concepts and more informative and informative than traditional capacity concepts.

<a id="S267"></a>
**Original · PDF p.37:** • 解耦性：PRCR 将复杂的缓存问题分解为两个层次：底层是缓存放置策略的设计， 上层是针对不同请求模式的传输策略。这种分解使得问题的分析更加清晰。
**English:** • Decodency: PRCR breaks complex cache problems down into two levels: the bottom is the design of the buffer storage policy for the design of the bottom: the bottom is the design of the buffer storage policy for the design of the bottom; the upper bottom is the transmission strategy for different request modes. This breakdown makes the analysis of the problem clearer.

<a id="S268"></a>
**Original · PDF p.37:** • 通用性：PRCR 框架天然适用于异构设定——文件大小不同、缓存容量不同、请求 分布不同都可以直接纳入，无需额外假设。
**English:** • Generality: The PRCR framework is naturally applied naturally to the isi is settings that are naturally applicable to the isi iss creations - documents of different sizes, different cache capacity, different request distribution, different distribution of requests can be incorporated directly and without extra assumptions.

<a id="S269"></a>
**Original · PDF p.37:** 从数学上讲，PRCR 是一个凸多面体，其边界由一系列线性不等式刻画。Chang 等 人的核心任务就是找到这些不等式的精确形式，并证明它们既是必要的（下界）也是充 分的（可达）。
**English:** The PRCR is mathematically a contaced polycalalal mass whose boundaries are defined by a series of linear variations in linear variations and different types of drawings. The core task of people like Chang and others is to find precise forms of these variations and to prove that they are both necessary (low below) and sufficient (reachable) to be found and proved both necessary (low below) and adequate (attainable).


<a id="pdf-page-38"></a>
## PDF page 38

<a id="H051"></a>
### 2.5.2 线性不等式导出
**English:** 2.5.2 Derivation of linear inequalities

<a id="S270"></a>
**Original · PDF p.38:** Chang 等人的核心技术贡献之一，是从信息论的基本原理出发，推导出28 个线性 不等式，这些不等式构成了PRCR 的完整下界刻画。这些不等式分为五个实例，每个实 例对应一类不同的信息论约束。 非负性约束：最基本的约束，任何速率不能为负：
**English:** One of the core technical contributions of Chang et al. et al. et al. is that one of the core technical contributions of the technology is to derive 28 linear variations, based on the basic rationale of information theory, which are 28 linear variations and variations that form the complete lower-bottom-cro-ming of the PRCR, which form the complete sub-ctal engrass of the full PRCR. These variations are divided into five examples, each of which corresponds to a different type of philist binding on a different type of anthem. Non-ne negative binding: the most basic bindings, no rate of any rate, cannot be negative: the most basic constraints, no rate of any rate can be negative: the most basic constraints, no rate of any negative: Non-ne negative constraints: the most negative binding: the most basic constraints, no rate of any rate can be negative: no rate of any negative constraints, no rate of constraints, no-ne constraints: non-ne-ne binding: no-ne bindings. non-ne constraints: non-ne binding: non

<a id="E046"></a>
**Equation E046 · PDF p.38 · low confidence**

**Original source text:** R(1,1) ≥0, R(1,2) ≥0, R(2,1) ≥0, R(2,2) ≥0

![Original equation E046](assets/equations/E046.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S271"></a>
**Original · PDF p.38:** 单用户解码约束：对于任何请求模式，单个用户必须能够从其缓存和接收到的广播 消息中解码出所请求的文件。以请求模式(i, j) 为例，用户1 需要解码文件Wi，用户2 需要解码文件Wj。由可解码条件与数据处理不等式，可得：
**English:** Single user decoding constraint: For any request mode, a single user must be able to decode the requested file from its cache and received broadcast messages from the radio message received from the individual user to decode the requested file from any request mode. For example, user 1 requires decoding file Wi (i, j) for request mode (i, j) for example, user 1 needs decoding file Wi file decode file (i, j) for example, user 1 needs decoding file Wi file (i, j) for user 1 needs decoding file Wi file and user 2 needs de decoding file Wj. For each request mode, it is available by means of de decoding conditions that differ from data-processing data processing (DDP) data, depending on the de decoding condition by the de decoding condition of the decoding to a decoding. Available:

<a id="E047"></a>
**Equation E047 · PDF p.38 · low confidence**

**Original source text:** R(i,j) + M1 ≥H(X(i,j), Z1) ≥H(Wi) = Fi

![Original equation E047](assets/equations/E047.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E048"></a>
**Equation E048 · PDF p.38 · low confidence**

**Original source text:** R(i,j) + M2 ≥H(X(i,j), Z2) ≥H(Wj) = Fj

![Original equation E048](assets/equations/E048.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S272"></a>
**Original · PDF p.38:** 对所有i, j ∈{1, 2}，共8 个不等式。 双用户联合解码约束：当两个用户请求不同文件时，他们的联合信息（缓存+ 接收 消息）必须足以恢复两个文件。例如对于请求模式(1, 2)：
**English:** 8 different types for all i, j ⁇ j {1 {1, 2}, 2}, 8 different types. Double-user joint decoding constraints: When two users request different files, their combined information (cache + receiving messages) must be sufficient to restore two files. For example, for request mode modes (1,2: 2) for requests modes (1,2: 2: 2: 2: 2): For example, for requests modes (1,2: 2): For requests, for two requests for two files, their combined information (cache + receiving messages) must be sufficient to restore two files. For example, for two files, for two requests (for example, for two requests modes (: 1: 2)::: for example for requests mode 1:: for requests mode: 1::::

<a id="E049"></a>
**Equation E049 · PDF p.38 · low confidence**

**Original source text:** R(1,2) + M1 + M2 ≥H(X(1,2), Z1, Z2) ≥H(W1, W2) = F1 + F2

![Original equation E049](assets/equations/E049.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S273"></a>
**Original · PDF p.38:** 类似地对(2, 1)，共2 个不等式。 两个请求模式的联合约束：这是更精细的约束，考虑两个不同请求模式下的传输速 率与缓存之间的关系。例如：
**English:** Similarly re-arar re (2, 1), there are two different variants of two different types. Two request mode joint bindings of two request mode models: these are more fined bindings, considering the relationship between transmission speed rates under two different request mode modes and the rate of transmission rates under two different request mode modes and the cache. For example: for example: the ratio of transmission speeds under two different request mode modes and the ratio of transfer rates in relation to cache. For example: for example: for example: the ratio of transmission rates under two different request mode modes and the ratio of transmission rates under two different request mode modes of two different request mode of different modes of transmission in relation to the cache.

<a id="E050"></a>
**Equation E050 · PDF p.38 · low confidence**

**Original source text:** R(i,1) + R(j,2) + M2 ≥H(X(i,1), X(j,2), Z2) ≥F1 + F2, ∀i, j ∈{1, 2}

![Original equation E050](assets/equations/E050.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S274"></a>
**Original · PDF p.38:** 其信息论推导基于：用户2 在两种请求模式下都需要解码某些文件，联合考虑这些传输 和其缓存，必须足以恢复两个文件。共8 个不等式。 最精细的联合熵约束：这是Chang 等人推导出的最强的不等式，需要更复杂的联合 熵操作。例如：
**English:** The info reasoning is based on the following information reasoning: User2 requires both modes of request to decode certain files under both request modes, and joint consideration of these transfers and their caches must be sufficient to restore two files, sufficient to restore both files. 8 different types total. 8 different variations are 8; the most fine combination entropon restraint is the finest joint entropon constraint: this is the strongest variation that Chang et al. et al. extrad and others have derived: this is the strongest variation of the most varied, and requires more complex combined americ angex operations. For example: For example: Chang et al. et al. et al. et al., this requires more complex combined amerl operation. For example, more complex combined americananone operations are needed. For example, for example, for example, more complex combined amerlex operations are required.

<a id="S275"></a>
**Original · PDF p.38:** R(1,2) + R(2,1) + M1 + M2 ≥2F1 + F2
**English:** R(1,2) + R(2,1) + M1 + M2 ≥2F1 + F2

<a id="S276"></a>
**Original · PDF p.38:** 推导过程涉及多个熵的链式展开、联合熵的下界估计以及解码条件的多次应用。以其中 一个为例：
**English:** The process of deriving the process involves chain-wide exercises of multiple aron arcyl multiple arts, lower-of-amerium lower-of estimates for co-mer, and multiple applications of decoding conditions and decoding conditions. One example is given as one example: one example: for example: one example: the multiple application of chain-sing multiple aron arcon multiple aron multiple chain-st multiple aron multiples, the lower-side estimation of the co-en sub-ameron, and multiple applications of decoding conditions.

<a id="S277"></a>
**Original · PDF p.38:** R(1,2) + R(2,1) + M1 + M2 ≥H(X(1,2)) + H(Z1) + H(X(2,1)) + H(Z2) ≥H(X(1,2), Z1) + H(X(2,1), Z2)
**English:** R(1,2) + R(2,1) + M1 + M2 ≥H(X(1,2)) + H(Z1) + H(X(2,1)) + H(Z2) ≥H(X(1,2), Z1) + H(X(2,1), Z2)


<a id="pdf-page-39"></a>
## PDF page 39

<a id="H052"></a>
### 第二章 编码缓存问题的基础理论
**English:** Chapter 2 Basic theory of coded caching

<a id="S278"></a>
**Original · PDF p.39:** ≥H(X(1,2), Z1, W1) + H(X(2,1), Z2, W1) ≥H(X(1,2), X(2,1), Z1, Z2, W1) + H(W1) ≥H(X(1,2), X(2,1), Z1, Z2, W1, W2) + H(W1)
**English:** ≥H(X(1,2), Z1, W1) + H(X(2,1), Z2, W1) ≥H(X(1,2), X(2,1), Z1, Z2, W1) + H(W1) ≥H(X(1,2), X(2,1), Z1, Z2, W1, W2) + H(W1)

<a id="E051"></a>
**Equation E051 · PDF p.39 · low confidence**

**Original source text:** = H(W1, W2) + H(W1) = F1 + F2 + F1 = 2F1 + F2

![Original equation E051](assets/equations/E051.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S279"></a>
**Original · PDF p.39:** 类似地共6 个不等式。这28 个不等式共同构成了PRCR 的完整下界。这28 个不等式中， 对于任意给定的参数(F1, F2, M1, M2)，Chang 等人通过分析参数区域内各不等式的冗余 关系，发现至多10 个不等式在给定参数下同时有效（非冗余），其余均可由这10 个推 导得出。 首先，对于任意给定的(F1, F2, M1, M2)，许多不等式是冗余的（被其他不等式隐 含）。通过逐类分析，28 个不等式可以简化为10 个有效不等式，分为两组： 单变量下界：
**English:** Similarly, there are six variations. These 28 variations together form the complete lower level of the PRCR. In 28 variations, of the different 28 variations, Chang et al. et al., by analysing the various redundancy relationships within the parameters range, by analysing the variable margins of the parameters. By analysing the variable margins of the parameters, the maximum 10 variants of up to 10 variants were found to be valid (non-duresundable) at the same time (non-dures) under the given parameter, with the remaining 10 extras to be derived from the 10 extras. First, many variations for arbitrary given parameters (F1, F2, F2, M1, M1, M2) are redundant (ind by other different kinds of implicits). Through a class-by-category analysis, 28 variations can be reduced to 10 effective variations, divided into two groups: Subdiheres of individual variables:

<a id="E052"></a>
**Equation E052 · PDF p.39 · low confidence**

**Original source text:** R(1,1) ≥a1 ≜max{0, F1 −M1, F1 −M2}

![Original equation E052](assets/equations/E052.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E053"></a>
**Equation E053 · PDF p.39 · low confidence**

**Original source text:** R(1,2) ≥a2 ≜max{0, F1 −M1, F2 −M2, F1 + F2 −M1 −M2}

![Original equation E053](assets/equations/E053.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E054"></a>
**Equation E054 · PDF p.39 · low confidence**

**Original source text:** R(2,1) ≥a3 ≜max{0, F2 −M1, F1 −M2, F1 + F2 −M1 −M2}

![Original equation E054](assets/equations/E054.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E055"></a>
**Equation E055 · PDF p.39 · low confidence**

**Original source text:** R(2,2) ≥a4 ≜max{0, F2 −M1, F2 −M2}

![Original equation E055](assets/equations/E055.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S280"></a>
**Original · PDF p.39:** 两变量和的下界：
**English:** Two variables and the lower boundary of the two variables of the sum of two variables and the lower boundary of the two variables of the sum: the bottom boundary of the two variables and the lower boundary of the two variables of the sum of the two variables and the lower boundary of the two variables and the lower of the lower boundary of the two variables of two variables and of the two variables and the two variables of the two variables and the lower of the two variables and the two

<a id="E056"></a>
**Equation E056 · PDF p.39 · low confidence**

**Original source text:** R(1,1) + R(1,2) ≥b1 ≜max{F1 + F2 −M2, 2F1 + F2 −M1 −M2}

![Original equation E056](assets/equations/E056.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E057"></a>
**Equation E057 · PDF p.39 · low confidence**

**Original source text:** R(1,1) + R(2,1) ≥b2 ≜max{F1 + F2 −M1, 2F1 + F2 −M1 −M2}

![Original equation E057](assets/equations/E057.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E058"></a>
**Equation E058 · PDF p.39 · low confidence**

**Original source text:** R(1,1) + R(2,2) ≥b3 ≜max{F1 + F2 −M1, F1 + F2 −M2}

![Original equation E058](assets/equations/E058.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E059"></a>
**Equation E059 · PDF p.39 · low confidence**

**Original source text:** R(1,2) + R(2,1) ≥b4 ≜max{F1 + F2 −M1, F1 + F2 −M2,

![Original equation E059](assets/equations/E059.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S281"></a>
**Original · PDF p.39:** 2F1 + F2 −M1 −M2, F1 + 2F2 −M1 −M2}
**English:** 2F1 + F2 −M1 −M2, F1 + 2F2 −M1 −M2}

<a id="E060"></a>
**Equation E060 · PDF p.39 · low confidence**

**Original source text:** R(1,2) + R(2,2) ≥b5 ≜max{F1 + F2 −M1, F1 + 2F2 −M1 −M2}

![Original equation E060](assets/equations/E060.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E061"></a>
**Equation E061 · PDF p.39 · low confidence**

**Original source text:** R(2,1) + R(2,2) ≥b6 ≜max{F1 + F2 −M2, F1 + 2F2 −M1 −M2}

![Original equation E061](assets/equations/E061.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S282"></a>
**Original · PDF p.39:** 这10 个不等式的具体取值（即max 中的哪个项被激活）取决于(F1, F2, M1, M2) 落 在参数空间的哪个区域。通过系统地分析这些激活条件，Chang 等人将整个参数空间划 分为6 个主要区域和11 个子区域。在每个子区域内，这10 个不等式具有固定的形式， 从而可以求解出PRCR 多面体的顶点。 进一步的分析表明，PRCR 多面体的顶点个数只能是2、4 或6，具体取决于(F1, F2, M1 , M2) 之间的大小关系所决定的参数区域。每个顶点对应一组4 个不等式取等号（且这 些等式线性独立）。Chang 等人枚举了所有参数区域，给出了全部28 个可能出现的顶点 的闭式表达式，任意具体参数配置下的有效顶点均为其中的子集。
**English:** The 10 variable specific values (i.e. which of the max is activated) of the 10 variable specific values are determined by which area of the parameter space (F1, F2, M1, M2), which falls in which area of the parameter space is in which parameter space (F1, F2, M1, M2). By systematically analysing these activation conditions, Chang et al. et al., by systematically analysing the activation conditions, the entire parameter space is divided into six major regions and 11 sub-regions. Within each sub-region, the 10 variants are fixed in a fixed form, so that they can solve the top points of the PRCR polyhorm polyhorar. Further analysis shows that the top number of the PRCR polyhordulance can only be 2, 4 or 6 in the range of 2, 4 or 6 in the range, depending on the relationship of the size between these activations (F1, F2, M1, M1, M2). Each top of the top dots is divided into four sets of four variable equations (and these types are line-line independent), and Chang et al.


<a id="pdf-page-40"></a>
## PDF page 40

<a id="H053"></a>
### 2.5.3 利用基本方案构造性可达证明
**English:** 2.5.3 利用基本方案构造性可达Proof

<a id="S283"></a>
**Original · PDF p.40:** 仅有下界是不够的，还需要证明这些下界是可以达到的。Chang 等人的另一个核心 贡献是提出了7 个基本的编码缓存方案，每个方案适用于特定的参数条件：
**English:** The lower limits alone are not enough, and they need to be proven that they can be reached. Chang et al. et al., another core contribution of Chang et al. et al., and others, is to contribute by presenting 7 basic code-based cache options, each of which applies to specific parameter conditions: each applies to specific parameters: each one applies to specific parameters: each one applies to specific parameter conditions: each one applies to specific parameters and conditions: each one applies to specific parameters.

<a id="S284"></a>
**Original · PDF p.40:** • Mix.Emp：适用于F1 = F2 = M1, M2 = 0。用户1 缓存W1 ⊕W2，用户2 缓存为 空。传输时根据请求模式发送相应文件。达到速率向量(F1, F1, F1, F1)。
**English:** • Mix. Emmp: applies to F1 = = 0 for F1 = = 0. User 1 Cache W1 ⁇ W2 for Cache W1 ⁇ W2 for Cache 1 for Cache W1 ⁇ W2 for Cache 2 for empty for user 2 for Cache 2 for empty. The corresponding file is sent according to the requested mode on transfer. The rate vector (F1, F1, F1, F1, F1, F1) is reached.

<a id="S285"></a>
**Original · PDF p.40:** • Emp.Mix：与Mix.Emp 对称，交换用户角色，适用于F1 = F2 = M2, M1 = 0。
**English:** • Emmp.Mip.Mix: Symmyms with Mix.Emp, Exchange user roles, for F1 = = 0 for F1 = = 0.

<a id="S286"></a>
**Original · PDF p.40:** • Ha.Fi：适用于F1 = F2 = M1 = M2。将每个文件平分为两半，用户1 存前半，用 户2 存后半。传输时发送异或包。达到速率向量(F1/2, F1/2, F1/2, F1/2)。
**English:** • Ha.Fi: applies to F1 = = M2 as applied to F1 = = M2. Splits each file squarely in two half, with the first half of the user1 in the first half of the file1 and the second half of the user 2 in the first half of the user1 and the second half of the first half in the first half of the user1 and the second half of the household2. Sends different or package at transfer. Reachs the velocity vector (F1/2, F1/2, F1/2, F1/2, F1/2).

<a id="S287"></a>
**Original · PDF p.40:** • 1.1.Cov：适用于max(M1, M2) ≤F1。两用户尽可能多地缓存文件1。达到速率向 量(F1 −min(M1, M2), F1 + F2 −M1, F1 + F2 −M2, F2)。
**English:** 1.1.Cov: applies to max(M1, M2) ⁇ F1 ⁇ F1. As many users as possible both users cache the file as much as possible. Both users cache the file as possible.

<a id="S288"></a>
**Original · PDF p.40:** • 1.2.Cov：适用于M1 ≤F1, M2 ≤F2。用户1 尽可能缓存文件1，用户2 尽可能缓 存文件2。达到速率向量(F1, F1 + F2 −M1 −M2, F1 + F2 −min(M1, M2), F2)。
**English:** • 1.2.Cov: This applies to M1 ⁇ F1, M2 XF2 for M1 XF1, M2 XF2 for the user 1. User1 caches files as much as possible for the first best possible caches and user2 as much as possible for the second caches for the second file. The rate vector of achievement is reached at the rate vector (F1, F1 + F1 + F2 − F2 −M1 − M1 − M2 — M2 — M2 — M2 & M2 — M2 F2, F2 + F2 + F1 + F1 + F2 − F2 −min (M1, M2, M2 ), F2 , F2.

<a id="S289"></a>
**Original · PDF p.40:** • 2.1.Cov：与1.2.Cov 对称，交换用户角色，适用于M1 ≤F2, M2 ≤F1。
**English:** 2.1.Cov Coov: Symm sym s ss. 1.2.Cov, exchange user roles applicable to M1 ~ F2, M2 ~ F2, M2 ~ F1 ~ F1 and M2 ~ F1.

<a id="S290"></a>
**Original · PDF p.40:** • 2.2.Cov：与1.1.Cov 对称，交换文件角色，适用于max(M1, M2) ≤F2。
**English:** 2.2.Cov Coov: Symmms to 1.1.Cov, the role of the exchange document, which is the role of the exchange document, applies to max(M1, M2), M2) ⁇ F2.F2.

<a id="S291"></a>
**Original · PDF p.40:** 这7 个基本方案本身只能达到参数空间中的某些特殊点。为了达到所有顶点，Chang 等人采用了空间共享技术：将文件分割成多个部分，对每个部分应用不同的基本方案， 然后将结果叠加。通过精心设计每个部分的分配比例，可以组合出任意凸组合的速率向 量。 对于每个顶点，Chang 等人给出了具体的空间共享方案，并验证了三个条件：
**English:** For all the cpt points, Chang et al. et al., for all the cap points, they use space-sharing techniques: to divide documents into multiple parts, apply different basic options for each component, and then add together results. By carefully designing the distribution ratio of each component, you can combine the velocity vector of any combination of any congegs by carefully designing the distribution ratio of each component, which allows you to combine the rate vector of any combination of any given velocity vectors. For each cap point, Chang et al. et. et. al. gave specific space-sharing options and validated three conditions:

<a id="H054"></a>
### 1. 所有子文件大小和子缓存容量非负；
**English:** 1. All subfile sizes and sub-cSub-c cache capacity of all subfile sizes and sub-c-cache-capacity of all subfiles in a non-ne negative size and non-ne negative size of non-ne negative of all sub-file sizes and sub-cs of size and sub-c-cSub-cr-decage capacity;

<a id="H055"></a>
### 2. 每个子方案满足其适用条件；
**English:** 2. Each subprogramme programme shall satisfy the conditions under which it is applicable and the conditions under which it is applicable;

<a id="H056"></a>
### 3. 速率计算正确。
**English:** 3. The rate is correctly calculated.

<a id="S292"></a>
**Original · PDF p.40:** 这些构造性证明表明，所有28 个顶点都是可达的。由于PRCR 是凸多面体，其内部的 任何点都可以表示为顶点的凸组合，因此通过时间共享或空间共享，任何满足28 个不 等式的速率向量都是可达的。这就完成了可达性的完整证明。 Chang 等人的方法论框架并不局限于N = K = 2 的情形。Chang 等人明确指出，这 五类不等式的推导思路可以推广到任意N 和K：
**English:** As the PRCR is a condic polycal mass, any point within it can be represented as a congded toppoint combination, and any velocity vector that meets 28 non-equi equivalents is achievable through time- and space-sharing, and any vector of rate that meets 28 non-equi equivalents is available through time- and space-sharing. This completes the complete proof of accessibility. Chang et al. et al. et al., et. et. al. et. al., and Chang, et. others, have done the complete proof of accessibility. Chang et. et. et. al. et. others, the methodological framework is not limited to the situation of N = . Chang et. al., and others, it is clear that these five different types of reasoning can be extended to any N and K: K: K: N and K: K: K: K: K: complete proof of availability. Chang et. al. et. others, and others, Chang, and others, Chang and it is clear that these five different types of different kinds

<a id="S293"></a>
**Original · PDF p.40:** • 1. N K 个非负性约束
**English:** 1. NK 1.N K 1.N K 1.N K individual non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-binding non-binding non-binding non-ne non-ne non-ne non-ne non-ne non-ne non-binding 1.

<a id="S294"></a>
**Original · PDF p.40:** • 2. N · N K 个单用户解码约束
**English:** • 2. N/N.N.N K individual user-only single-user decoding code decoding binding coding decoding for binding bindings (COd code decoding binding for & 2.N & N.N.N.N.N K individual user decoding for individual user decoding of single-user decoding of individual coding of individual user decoding of individual coding of user decoding of bounds for • 2.


<a id="pdf-page-41"></a>
## PDF page 41

<a id="H057"></a>
### 第二章 编码缓存问题的基础理论
**English:** Chapter 2 Basic theory of coded caching

<a id="S295"></a>
**Original · PDF p.41:** • 3. 针对不同请求模式的联合解码约束
**English:** • 3. 3. 3. 3. 3. 3. 3. 3. 3. 3. 3. 3. 3. 3. 3. 3. 3. Joint de-coding joint code-decode-d joint de-d-dds-ds-bound joint-dds-ds-bound joint-ds-ds-bound joint-decoding (J code-ded-dds binding (JD-ds-bound binding) (JD binding) for different request modes for different request patterns.

<a id="S296"></a>
**Original · PDF p.41:** • 4. 两个请求模式联合约束，数量更多
**English:** 4. 4. Two request modalities are jointly bound jointly and in a larger number of more and more numerous, two request modalities, and two request modalities are jointly bound jointly and jointly binding, and in more number, more numerous and more numerous, and more numerous, and more numerous, two request modalities.

<a id="S297"></a>
**Original · PDF p.41:** • 5. 更精细的联合熵约束，需要更复杂的推导
**English:** • 5. finer joint americ restraints, more finely combined amer restraints, requiring more complex inferences and tr 5. sophisticated int-and foramer bindings, requiring more complex intr transport and more complex intr transport.

<a id="S298"></a>
**Original · PDF p.41:** 对于N = K = 3，总不等式数量超过933 个[31]。虽然手工分析所有这些不等式已 经非常困难，但Chang 等人展示了如何通过计算机辅助的方式进行处理：对于给定的具 体参数值，可以列出所有不等式，然后使用线性规划求解器找到最优解和活跃不等式。 Chang 等人给出了三个N = K = 3 的示例：
**English:** For N = , the total variable is more than 933 in total variations of more than 933 . While it is difficult to analyse all these variations manually. Although it is difficult to analyse them manually by hand, Chang et al. et al. showed how they were handled in a computer-assisted way: for given specified physical parameters, all variations can be listed, and then the best resolution and active difference can be found using linear planning solvers. Chang et al. gave three examples of three N = : Three N = : Chang et. et. et. al. gave three examples of the three N = Z = : : Chang et. et. et. et. et. others gave examples of three N = : 3 N = : Three examples of three N = :: Three:

<a id="S299"></a>
**Original · PDF p.41:** • 示例1：文件大小(1, 2, 3)，缓存容量(1, 2, 3)，特定请求分布，得到¯R = 25/16，可 达方案是1.2.Cov 的扩展。
**English:** • Example 1: Example 1: The file size (1, 2, 3, 3), the file size (1, 2, 3), cache capacity (1, 2, 3, 3), the specific request distribution, the specific request distribution, the distribution of the request, the distribution of the request, the extension of the ` ⁇ to ` , the extension of the package to 1.2.Cov, which is 1.2.Cov.

<a id="S300"></a>
**Original · PDF p.41:** • 示例2：相同参数但请求分布不同，需要引入一种新的不等式类型，得到¯R = 5/2， 可达方案需要更复杂的编码结构。
**English:** • Example 2: Example 2: The same parameters are the same but different distribution of requests, and a new variable type needs to be introduced that requires the introduction of a new variable type to get ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ X ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . ... .... .... ........

<a id="S301"></a>
**Original · PDF p.41:** • 示例3：均匀文件大小和缓存容量(1, 1, 1)，均匀请求分布，得到¯R = 1，可达方案 是Ha.Fi 到三维的扩展。
**English:** • Example 3: The uniform file size and cache capacity of the uniform file size and cache capacity (1, 1, 1), the uniform request for distribution, the uniform request distribution, the request for distribution, the ` , the reachable solution is an extension from Ha.Fi to 3D. The extension from Ha. Fi to 3D.

<a id="S302"></a>
**Original · PDF p.41:** 这些示例表明，Chang 等人提出的框架不仅可以处理N = K = 2 的完整刻画，也 为更大规模问题的研究提供了方法论基础——通过计算机辅助求解线性规划，可以逐步 发现新的不等式类型和新的编码方案。 Chang 等人的PRCR 框架天然支持任意请求分布，因此可以无缝地处理相关性。通 过求解线性规划，可以得到考虑相关性的最优速率。
**English:** These examples suggest that the framework proposed by Chang et al. et al. et al. suggested not only could deal with the complete drawings of N = , but also provide a methodological basis for research on larger-scale issues – a gradual discovery of new types of variations and new coding options through computer-aided solution line-line planning, which can gradually identify new types of different and new coding options. Chang et al. et al.'s PRCR framework naturally supports the distribution of arbitrary requests, so that relevance can be handled seamlessly. Through the & X-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-r-

<a id="H058"></a>
### 2.6 面点转换算法
**English:** 2.6 H-to-V conversion algorithm

<a id="S303"></a>
**Original · PDF p.41:** 在编码缓存问题的求解中，需要将线性约束的不等式描述转化为多面体的生成元描 述。当问题规模扩展至N = 3 文件K = 2 用户时，变量数量随参数规模呈指数增长，手 工推导已不可行，需借助计算机辅助的高效面点转换算法完成求解。本节介绍对偶描述 法与Benson 算法。
**English:** In the solution to the encoded caching problem, the variable description of the linear bindings of the different types of the different description of the different types of the linear binding constraints is required to be converted to the generation meta-map description of the polyc face. When the size of the problem is extended to N = 3 file K = 2 users, the number of variables increases exponentially with the size of the parameter, the number of variables increases exponentially with the size of the parameter, the manual hand is the work dedi extrapolation is no longer feasible and the solution needs to be done with computer-assisted efficient face-end face-point conversion algorithms. This section describes the a go-up description method and the Benson algorithm.

<a id="H059"></a>
### 2.6.1 对偶描述法
**English:** 2.6.1 dual description method

<a id="S304"></a>
**Original · PDF p.41:** 对偶描述法（Double Description Method）[40] 是由Motzkin 等人提出的一种用于多面 体表示转换的核心算法。该算法在多面体的两种等价描述之间建立双向转换：不等式 描述（H-representation）和生成元描述（V-representation）。cddlib 库（及其Python 接口 pycddlib）正是基于这一算法实现的。 一个凸多面体P ⊆Rd 可以用两种等价的方式描述：
**English:** The Mup-tectual description is a core algorithm for multi-face conversions proposed by et al. et al. et al., which establishes a two-way conversion between two equivalent price descriptions of poly-faced polyms. This algorithm establishes a two-way conversion between two price equivalents descriptions for poly-faceds. It is a two-way conversion between the two equivalents of two price descriptions: non-variation: non-variation (H-reprepreprepresentation) and generation meta-description (V-representation). cddlib library (and its Python interface pyccdddddlib) is based on this algorithm. A contmed face P ⁇ Rd can be described in two equivalent price ways: a contmable P ⁇ Rd can be described in two equivalent price: two equivalent price: a equiddddd modment. cdlib is achieved on this algorithm. This algorithm is based on this algorithm. A contmpht mass P


<a id="pdf-page-42"></a>
## PDF page 42

<a id="S305"></a>
**Original · PDF p.42:** 不等式描述（H-representation）：多面体表示为有限个线性不等式和等式的交集
**English:** Dist differential description (H-representation): Polyhedid is expressed as a limited conflual of conflusor of a limited conflusor of linear differences in the linear patterns of the linear differences and equations of limited linear and equilyc conflused confluses of a limited linear patterns of differences and equations of a limited linear patterns and equations of a limited conflusy and equation equations of a limited conflusy of linear patterns and equations of a limited conoms of linear lines.

<a id="E062"></a>
**Equation E062 · PDF p.42 · low confidence**

**Original source text:** P = {x ∈Rd | Ax ≤b, Aeqx = beq}, (2.22)

![Original equation E062](assets/equations/E062.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S306"></a>
**Original · PDF p.42:** 其中A ∈Rm×d，b ∈Rm 定义m 个不等式约束。 生成元描述（V-representation）：多面体表示为顶点的凸组合加上生成元的非负组合
**English:** Among these, a ⁇ Rmxd, b ⁇ Rm definition mm m is defined m of a different type of different type constraint. Gene meta description (V-representation): -face is a con combination of cons that are the top point of the top point and the generation of the macro is a combination of conms that are the top point plus the non-ne negative group of non-ne negative groupings plus the non-ne negative group of non-ne grouping of the non-ne group of non-ne grouping of the resulting macros to generate the widgets. Gene metamm definition mm of m of the ⁇ Rm. of the ⁇ Rm. of the range of different types of constraints. Gene metamm. Gene metamation (V-representation: -representation: polyhals are a con group of the top point cons, plus a non-ne group of the non-ne group of the generation met by the resulting the generation of the component to the generation a widget of the generation a macro

<a id="E063"></a>
**Equation E063 · PDF p.42 · low confidence**

**Original source text:** P = conv({v1, . . . , vn}) + cone({r1, . . . , rs}), (2.23)

![Original equation E063](assets/equations/E063.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S307"></a>
**Original · PDF p.42:** 其中vi 是顶点，rj 是生成元，conv 表示凸包，cone 表示锥包。 对偶描述法的核心思想是维护多面体的对偶描述对(A, V )，其中：
**English:** Of which vi is the vi at the top, rj is the generator metre, conj is the conv is the cone, conv is the concv is the concig for the concig, cone is the cone for the conic. The central idea of the med description of the medds is to maintain the medds of the meds of the polycythals (A, V). The core idea of the med description is to preserve the medomatic description of the meds of the polycyth (A, V), where:

<a id="S308"></a>
**Original · PDF p.42:** • A 是不等式矩阵，定义当前多面体P = {x | Ax ≥0}（为简化讨论，考虑齐次形 式）；
**English:** • A is an variable matrix, which defines the current polyhythygen P = {x ⁇ ⁇ ⁇ Ax; (for simplified discussion, consider sydddddd formats); (for simplified discussion, consider sydddd formats); (for simplified discussion, consider syddddd X); (for simplified discussion, consider sydddddds); (for simplified discussion); (for simplified discussion, consider syddd tangles); (for simplified discussion, consider sydddds); (for simplified discussion, consider sydddds); (for simplified discussion, consider sydddds); (for simplified discussion, consider syddd ); (A) A is an variable matrix; array; a matrix, a variable array, defining the current polyhty P = {x {xx {x ⁇ x ⁇ ⁇ ⁇ ⁇ ⁇ x; (for simplified discussion; to simplify simplified discussion; to simplify the stt & X-dd X-ddddddd

<a id="S309"></a>
**Original · PDF p.42:** • V 是生成元矩阵，其行向量vi 满足Avi ≥0，且所有可行点可表示为这些生成元 的非负组合。
**English:** • V is the generation metr array V is the generation met by Avi ⁇ 0 in the vector vi of the resulting met a met avi ⁇ 0, and all viable points can be expressed as a non-ne negative combination of these generator elements. All available points are non-ne negative combinations. All viable points are non-negative combinations of these generator elements.

<a id="S310"></a>
**Original · PDF p.42:** 这两个描述必须满足对偶性条件：
**English:** These two descriptions must satisfy the condition of homity: the two descriptions must satisfy the condition of homity: the requirement of the homity must be met: the two descriptions must meet the condition of the homity: the requirement of the homity must meet the condition of the homity: the requirement of the chotytytyness must be met: the two descriptions must meet the condition of the chotytyness: the requirement of the chotytyty.

<a id="S311"></a>
**Original · PDF p.42:** }
**English:** }

<a id="E064"></a>
**Equation E064 · PDF p.42 · low confidence**

**Original source text:** {∑

![Original equation E064](assets/equations/E064.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E065"></a>
**Equation E065 · PDF p.42 · low confidence**

**Original source text:** . (2.24)

![Original equation E065](assets/equations/E065.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E066"></a>
**Equation E066 · PDF p.42 · low confidence**

**Original source text:** P = {x | Ax ≥0} =

![Original equation E066](assets/equations/E066.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S312"></a>
**Original · PDF p.42:** λivi | λi ≥0 i
**English:** λivi | λi ≥0 i

<a id="S313"></a>
**Original · PDF p.42:** 算法通过迭代方式构建多面体的对偶描述。初始时，从一组已知的生成元（如标准 单纯形的顶点）和对应的不等式开始。当需要添加一个新的不等式约束aTx ≥0 时，算 法执行以下步骤：
**English:** Al algorithms construct the interms of polyh polyhs to the intermorms by an iterative approach. At the initial start, the algorithm constructs the polyh face polymulths 'mort description of the pair of the pairs. The algorithm starts with a known set of generation elements (e. g. standard simple-form a point at the top of a simple standard, simple form) and the corresponding variation. When a new variable binding aTx ⁇ 0 is needed, the algorithm executes the following step: When a new variable type of aTx ⁇ 0 is added, the algorithm executes the following step: When a new variable binding aTx ⁇ 0, the algorithm executes the following step: when a new variable type of aTx ⁇ 0 is required: when a new a different type of constraint aTx ⁇ 0, the algorithm executes the following step: The algorithm executes the following step: when a new step: the next step is to add a new a variable atx ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ~ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇

<a id="H060"></a>
### 1. 分类现有生成元：根据与新不等式的关系，将现有生成元分为三类：
**English:** 1. 分类现有Generators：根据与新不等式的关系，将现有Generators分为三类：

<a id="E067"></a>
**Equation E067 · PDF p.42 · low confidence**

**Original source text:** J+ = {i | aTvi > 0} (满足不等式) (2.25)

![Original equation E067](assets/equations/E067.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E068"></a>
**Equation E068 · PDF p.42 · low confidence**

**Original source text:** J0 = {i | aTvi = 0} (边界上) (2.26)

![Original equation E068](assets/equations/E068.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E069"></a>
**Equation E069 · PDF p.42 · low confidence**

**Original source text:** J−= {i | aTvi < 0} (违反不等式) (2.27)

![Original equation E069](assets/equations/E069.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H061"></a>
### 2. 生成新顶点：对于每一对(i, j) ∈J+ × J−，构造新的生成元
**English:** 2. 生成新顶点：对于每一对(i, j) ∈J+ × J−，构造新的Generators

<a id="E070"></a>
**Equation E070 · PDF p.42 · low confidence**

**Original source text:** vnew = (aTvj)vi −(aTvi)vj. (2.28)

![Original equation E070](assets/equations/E070.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S314"></a>
**Original · PDF p.42:** 这个新生成元满足aTvnew = 0，且是vi 和vj 的线性组合。
**English:** This new generation element meets aTvnew = 0 for aatTvnew=0 and is a linear combination of vi and vj. This new generation element is a linear combination of vi and vj.

<a id="H062"></a>
### 3. 更新生成元集合：新生成元集合由J+、J0 和新生成的vnew 组成
**English:** 3. 更新Generators集合：新Generators集合由J+、J0 和新生成的vnew 组成

<a id="E071"></a>
**Equation E071 · PDF p.42 · low confidence**

**Original source text:** Vnew = {vi | i ∈J+ ∪J0} ∪{vnew | (i, j) ∈J+ × J−}. (2.29)

![Original equation E071](assets/equations/E071.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-43"></a>
## PDF page 43

<a id="H063"></a>
### 第二章 编码缓存问题的基础理论
**English:** Chapter 2 Basic theory of coded caching

<a id="H064"></a>
### 4. 冗余消除：由于生成的新生成元数量可能很大，需要进行冗余消除，保持生成元
**English:** 4. 冗余消除：由于生成的新Generators数量可能很大，需要进行冗余消除，保持Generators

<a id="S315"></a>
**Original · PDF p.43:** 集合的极小性。
**English:** The con pool of the smallness of the con pool.

<a id="S316"></a>
**Original · PDF p.43:** 给定不等式系统Ax ≥b，对偶描述法通过以下步骤计算顶点和生成元：
**English:** Ax ⁇ b for a given differential system Ax ⁇ b for a differential system with a membran description that calculates the vert point and the generation element by the following steps to calculate the verte and the generation element by the following steps: the cap and generation meta and the generation element: the number of steps: the number of the cap and the generation element by the following step: the number of steps to calculate the cap and the generation element: the number of the vert and the number of the vert variance system Ax ⁇ b, the number of the ag and the number of steps: the following step: the following step to calculate the cap and the generation element: the number of the vert and the generation element: the number of the vert for the given differentials range system Ax ⁇ b, the number of the selected differential system Ax ⁇ ⁇ b, the number of the a x ⁇ ⁇ ⁇ X ⁇ b, the number to the number description the number of the number by the

<a id="H065"></a>
### 1. 齐次化：引入齐次坐标，将仿射不等式转化为齐次不等式
**English:** 1. Qi-tit-dialing: Introduction of the Q-sub-coordinate sub-coordinates to bring the Q-sy-co coordinates and convert the imitation variable variants from imitation to a t-co-tra-co-tra-co-co-tra-co-co-tra-co-tra-co-tra-co-co-co-tra-co-co-cot-cot-fra-fra-cot-fra-fra-cot-fra-co coordinates to a single-co-co-tra-co-tra-co-co-tra-co-co-fra-co-fra-fra-co-fra-co-fra-fra-fra-co coordinates, which converts the imimetric difference variable variations of different variations-co-co-co-co-co-co-co-tra-co-fra-fra-fra-fra-fra-fra-co-fra-fra-co-fra-fra-fra-fra-fra-fra-fra non-fra-fra non-fra non-co-fra-fra-fra non-fra non-

<a id="E072"></a>
**Equation E072 · PDF p.43 · low confidence**

**Original source text:** Ax −bx0 ≥0, x0 ≥0. (2.30)

![Original equation E072](assets/equations/E072.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H066"></a>
### 2. 初始化：从初始锥体开始，其生成元为d + 1 个线性无关的向量（如单位坐标向量
**English:** 2. 初始化：从初始锥体开始，其Generators为d + 1 个线性无关的向量（如单位坐标向量

<a id="S317"></a>
**Original · PDF p.43:** 及其和）。
**English:** and its and) and the " and) and the " and " and " and " and " and " and ").) (and) and (and).) and (and) and (and) and (and) and (and) and (and).) and (and).) and (and) and (and) and (and) and (and) and (and) and (and) and (and) and (and) and (and) and (and) and (and).) and ( and ( and) and (and) and (and) and (and) and (and) and ( and) and ( and) and ( and) and ( and) and ( and) and ( and) and ( and) and ( and) and ( and) and ( and) and ( and) and) and ( and)) and

<a id="H067"></a>
### 3. 迭代添加不等式：逐个添加齐次不等式，每次使用上述的生成元更新过程。
**English:** 3. 迭代添加不等式：逐个添加齐次不等式，每次使用上述的Generators更新过程。

<a id="H068"></a>
### 4. 去齐次化：处理完所有不等式后，将齐次坐标转换回仿射坐标，得到顶点和生成
**English:** 4. De-integration sequencing: after all variations have been processed, the equi-coordinates are converted and the cum-coordinates are converted to the following different variants and the coordinates of the same similar-ecocods are converted back to the following similar-ecometric coordinates, the top points are obtained and generated at the top point and the top point is generated and generated; the top point is obtained and the top point is generated; the coordinates are generated and generated: after all differences are processed, all differences are processed, the coordinates are processed and all differences are processed and the coordinates of the cum-im-im-coed coordinates are converted and converted back to the following coordinates, obtained and generated at the top point and generated the top point and the generation of the top point and the generation and generation of the generation.

<a id="S318"></a>
**Original · PDF p.43:** 元
**English:** Yuan dollars of the dollar large Yuan parts of the dollar large parts of the currency parts of the dollar large Yuan parts of the dollar large parts of the currency parts of the dollar large parts of the currency parts of the dollar large parts of the currency parts of the dollar large parts of the currency parts of the dollars of the dollar large parts of the dollars in the currency parts of the dollars in the dollars parts of the dollars in the currency large parts of the dollars in dollars won Yuan large monetary large Yuan

<a id="S319"></a>
**Original · PDF p.43:** )
**English:** )

<a id="S320"></a>
**Original · PDF p.43:** (v1 , v2
**English:** (v1 , v2

<a id="S321"></a>
**Original · PDF p.43:** , . . . , vd
**English:** , . . . , vd

<a id="S322"></a>
**Original · PDF p.43:** v =
**English:** v =

<a id="E073"></a>
**Equation E073 · PDF p.43 · low confidence**

**Original source text:** （当v0 > 0 时，对应顶点） (2.31)

![Original equation E073](assets/equations/E073.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S323"></a>
**Original · PDF p.43:** v0 v0
**English:** v0

<a id="S324"></a>
**Original · PDF p.43:** v0
**English:** v0

<a id="E074"></a>
**Equation E074 · PDF p.43 · low confidence**

**Original source text:** r = (r1, r2, . . . , rd) （当r0 = 0 时，对应生成元） (2.32)

![Original equation E074](assets/equations/E074.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S325"></a>
**Original · PDF p.43:** 给定顶点集合{vi} 和生成元集合{rj}，对偶描述法可以通过对偶原理计算不等式描述：
**English:** A given top point assembly {vi} and generation of a met {rj} of a given top point {vi} and generation of a met {rj} {rj}, and the me-mial description can calculate a different-level description by calculating the me-temporic characterization by calculating the stttd variant by calculating the me-ty-co-theorory principle: a si-tt-cou by calculating the different-gdd by calculating the sti-ty-the-co-theory principle: a different-level description by calculating the me-miyms can by calculating the me-theor-theorororororts principle by a different-ty different-tial description: a sys of the me-theor-theor-theor-thets the sum of the sum {vi ⁇ {vi} and generate a combination {vi} and {vi} and generate a set {r ⁇ } {r} {vi} and generate the sum {vi} { { { { {

<a id="H069"></a>
### 1. 构建对偶锥：将原多面体的生成元作为对偶锥的不等式约束
**English:** 1. 构建对偶锥：将原多面体的Generators作为对偶锥的不等式约束

<a id="S326"></a>
**Original · PDF p.43:** vT i y ≥0, rT
**English:** vT i y ≥0, rT

<a id="E075"></a>
**Equation E075 · PDF p.43 · low confidence**

**Original source text:** j y ≥0. (2.33)

![Original equation E075](assets/equations/E075.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H070"></a>
### 2. 求解对偶锥的生成元：使用对偶描述法计算对偶锥的生成元{uk}。
**English:** 2. 求解对偶锥的Generators：使用dual description method计算对偶锥的Generators{uk}。

<a id="H071"></a>
### 3. 转换回原空间：对偶锥的生成元uk 对应原空间的不等式uT k x ≥0。
**English:** 3. 转换回原空间：对偶锥的Generatorsuk 对应原空间的不等式uT k x ≥0。

<a id="H072"></a>
### 4. 处理仿射部分：对于非齐次多面体，需要额外处理常数项。
**English:** 4. Treatment of imitation components: For non-comc-co-co-co-sub-co-cot-cod polyhed polyhthalether, additional constant items would need to be treated in additional constant constants.

<a id="S327"></a>
**Original · PDF p.43:** 对偶描述法的核心思想的正确性基于以下关键定理：
**English:** The validity of the core idea of the description of the medds of the meds is based on the following key fundamental theaely basis based key theaelytic theae thesis: The validity of the core idea of the central idea of the medds of the meds description of the meds is based on the following key theae the following key thealine based on the following key thearets:

<a id="S328"></a>
**Original · PDF p.43:** 定理2.6.1. 对偶描述基本定理：对于任意凸多面体P，存在有限的不等式集合A 和有限 的生成元集合V ，使得
**English:** Theor 2.6.2.1. The basic theorics of the doll description is the basic theoric of the basic theorics of the doll description: for any cond polyh face surface P, there are limited he ori-level assembly A and limited generation element assembly V of the resulting component A-different assembly and limited generation element assembly V-cond V, which allows for a limited heterogenic assembly of limited hetts of a limited diversity A and limited generation element V of a limited generation elemental assembly V, allowing the generation of a limited generation elemental assembly V to allow for any of any conded polyh face surface body P to describe the basic theororororus basic theorics of the basic theoric: for any of any cond meds of any con polyh surface P, there are limited hems of a limited hets of a limited diversity, a limited diversity A, and limited number A and limited generation element, generation, generation, generation, generation, assembly V, which allows the generation, to allow the generation V, to allow the generation, generation

<a id="S329"></a>
**Original · PDF p.43:** }
**English:** }

<a id="E076"></a>
**Equation E076 · PDF p.43 · low confidence**

**Original source text:** {∑

![Original equation E076](assets/equations/E076.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E077"></a>
**Equation E077 · PDF p.43 · low confidence**

**Original source text:** , (2.34)

![Original equation E077](assets/equations/E077.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E078"></a>
**Equation E078 · PDF p.43 · low confidence**

**Original source text:** P = {x | Ax ≥0} =

![Original equation E078](assets/equations/E078.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S330"></a>
**Original · PDF p.43:** λivi | λi ≥0 i
**English:** λivi | λi ≥0 i

<a id="S331"></a>
**Original · PDF p.43:** 且A 和V 互为对偶。
**English:** And A and V are pairs.

<a id="S332"></a>
**Original · PDF p.43:** 定理2.6.2. 生成元更新定理：设P = {x | Ax ≥0} 的生成元集合为V 。添加新不等式 aTx ≥0 后，新多面体P ′ = {x | Ax ≥0, aTx ≥0} 的生成元集合为
**English:** Theort 2.6.2. Gene metre update the theorts: the generation mot update the theoror of the generation met by the P = ⁇ x ⁇ ⁇ Ax. The generation of the required elements set P = ⁇ V is the generation element assembly of V from P = ⁇ Ax ⁇ Ax ⁇ 0. After adding a new aTx ⁇ 0, the new polyh P = new polyh P = ⁇ ⁇ ⁇ X ⁇ Ax ⁇ 0, aTxx ⁇ 0, aTx ⁇ 0 , aTx ⁇ ⁇ ⁇ ⁇ , aTx ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇

<a id="S333"></a>
**Original · PDF p.43:** {
**English:** {

<a id="S334"></a>
**Original · PDF p.43:** V ′ = V + ∪V 0 ∪
**English:** V ′ = V + ∪V 0 ∪

<a id="E079"></a>
**Equation E079 · PDF p.43 · low confidence**

**Original source text:** , (2.35)

![Original equation E079](assets/equations/E079.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S335"></a>
**Original · PDF p.43:** (aTvj)vi −(aTvi)vj | vi ∈V +, vj ∈V −}
**English:** (aTvj)vi −(aTvi)vj | vi ∈V +, vj ∈V −}

<a id="S336"></a>
**Original · PDF p.43:** 其中V +, V 0, V −根据与a 的内积正负分类。
**English:** Of which V + V +, V 0, V - classification of positive/no/no-no-no-no-no-/no-no-no-no-/no-no-/no-no-no-/no-no-/no-no- or negative-list classification based on the internal-cum-cum-cum-cum-cum-cum-ca-a.


<a id="pdf-page-44"></a>
## PDF page 44

<a id="H073"></a>
### 2.6.2 Benson 算法
**English:** 2.6.6.2.2.6.2.6.2 Benson Almor Al Alg Benson algorithm algorithms for the algorithms at Benson

<a id="S337"></a>
**Original · PDF p.44:** Benson 算法（Benson’s outer approximation algorithm）[41] 是求解线性多目标优化问 题的一种有效方法，由H.P. Benson 于1998 年正式提出，尤其适用于高维多目标优化场 景。本节同时介绍基于该算法实现的求解器Bensolve。该算法从初始外部逼近开始，通 过迭代求解单目标线性规划（称为标量化）逐步精化逼近，直至找到帕累托前沿的完整 描述。 对于线性多目标优化问题：
**English:** Benson algorithm (Benson's outer application of algorithm) is an effective method of solving the linear multi-objective optimization question, which was officially presented by H.P. Benson in 1998 and officially introduced by H.P. Benson in 1998, especially for high-dimensional multi-target optimization scenarios. This section also presents Bensolve, the solver that is based on the algorithm. The algorithm starts from the initial external approach, with the linear planning of the cross- over-over- over-alternating solution-proven goal-s line-lined goal-line planning (known as " marker quantification " ) gradually becoming closer from the initial external approach, and until the complete description of the Palreto front line forward is found. For linear multi-target optimization: Bensolve.

<a id="E080"></a>
**Equation E080 · PDF p.44 · low confidence**

**Original source text:** min{Px : x ∈A}, A = {x ∈Rn : Ax = c, x ≥0} (2.36)

![Original equation E080](assets/equations/E080.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S338"></a>
**Original · PDF p.44:** Benson 算法在目标空间中工作，考虑：
**English:** Benson algorithm works in target space, considering:

<a id="E081"></a>
**Equation E081 · PDF p.44 · low confidence**

**Original source text:** Q = PA, Q+ = Q + Rp

![Original equation E081](assets/equations/E081.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E082"></a>
**Equation E082 · PDF p.44 · low confidence**

**Original source text:** ≥ (2.37)

![Original equation E082](assets/equations/E082.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S339"></a>
**Original · PDF p.44:** 算法的目标是刻画Q+ 的帕累托前沿，即其非支配面的集合。 下面以数学描述的形式给出Benson 算法的简化流程。 输入：多目标线性规划问题，初始逼近多面体Q′
**English:** The algorithm is designed to cartw the front of the Parreto, which is the collection of the non-dominal surfaces, where Q+Q+ is carming the Pareto front of the Q+ Q-Q-Q-Palreto front, where the algorithm is designed to carming the non-domed surface of the non-domed surface. The simplified process of the Benson algorithm is given below in the mathematical description of the Benson algorithms is given a simplified process. Enter: -Tat multiple-purpose linear planning problems, which initially approach polyhedallineal planning problems, which are approaching the polyhalal Q'Q' ⁇ ' ⁇ ' Q’’’ Q’ ⁇ ’, the polyh face mass at the beginning, and which is approaching the polyhythal Q’ Q’ Q’’ Q’’’ Q’’’ , the poly face at the multiple face at the multi-line planning problem, which the multi linear plan question, the multi linear planning problem, which

<a id="S340"></a>
**Original · PDF p.44:** 0，原始多面体锥P
**English:** 0. p PPPP P..... p primitive polycoceyyyyyy the original poly the primary poly thes primary poly a.... . 0

<a id="S341"></a>
**Original · PDF p.44:** 输出：问题的真实投影Q 步骤：
**English:** Output: The real project Q step: Step Q: Step Q: Step Q: Step Q: Step Q Step: Output: The real project of the problem is the true project of the problem.

<a id="H074"></a>
### 1. 初始化迭代次数i ←0，初始化临时集合S ←∅。
**English:** 1. The initial initialization of the transal number of i ⁇ 0 i ⁇ 0 ⁇ 0, and initialization of the temporary collection of S ⁇ s to the temporary assembly S ⁇ .

<a id="H075"></a>
### 2. 当未满足终止条件时，重复执行：
**English:** 2. When the conditions for termination have not been met, repeat execution: Du execution: Du execution: Du execution: Du execution: Du execution: When the condition of termination has not been met, if repeat execution: Du execution: Du execution: Du execution: When execution: Du execution: Du execution: If the condition of termination has not been met the condition for termination, if repeat execution: Du execution: Du execution: When execution: Du execution: If execution does not meet the condition for termination, when execution does not fulfil the condition for termination, when repeat execution: Du execution: Du execution: If execution: Du execution: Du execution: When execution: Du execution: Du execution: When execution does not meet the condition for termination, when execution does not meet the condition for termination, when execution does not fulfil the condition for termination, when repeat execution: Du execution: If repeat execution: when execution: Du execution: when execution: Du execution: when execution: when the condition for termination has not met, if it the condition for termination is not met, if it condition for termination, when it does not the condition for termination, when the condition for termination. time

<a id="S342"></a>
**Original · PDF p.44:** (a) 对于当前逼近多面体Q′
**English:** (a) For the current approaching polyhyrethythyrethys(a) ⁇ ⁇ for the current approaching polyh near polyhyrethyrethys(a) RD plane multidimensional th ⁇ (mys(a) Q(a) Q(a) Q(a) Q( ⁇ ) for the current approaching near-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at-at polyhyyyyyyre polyh polyhyroid m polyhhh m currently approaching polyh surface m currently-at-at-at-at-at-at-at-at

<a id="S343"></a>
**Original · PDF p.44:** i 的每一个极方向d，执行：
**English:** d, execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: i per every polar direction dd of each polar direction d of i of each polar direction d, execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: i of each polar direction d of i at each polar direction d, execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: of each polar direction d of i of each polar direction d, execution of each polar direction d, execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: execution: per i

<a id="S344"></a>
**Original · PDF p.44:** • 求解以下线性规划问题：
**English:** • Solve the following linear planning issues:

<a id="S345"></a>
**Original · PDF p.44:** min yTA·,1:n1d s.t. yTA·,n1+1:n = 0 y ≥0 1Ty = 1
**English:** min yTA·,1:n1d s.t. yTA·,n1+1:n = 0 y ≥0 1Ty = 1

<a id="S346"></a>
**Original · PDF p.44:** • 如果最优值小于0，则将(y∗)TA·,1:n1 加入集合S，其中y∗是最优解。 (b) 如果S = ∅，则终止算法，返回Q = Q′
**English:** • If the best advantage value is less than 0, add (y*) TA. 1 : 1: n1 to the assembly S if the best good value is less than 0, of which y* is the best of the best solution. (b) If S = ⁇ , the algorithm is terminated and returns Q = Q = Q ' ⁇ ⁇ returns Q ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ , if S = = ⁇ ⁇ = ⁇ ; (b) If S = ⁇ ⁇ ⁇ ⁇ ⁇ = ⁇ ⁇ ; (b) If S = = ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ = ⁇ ; (b) If S = = ⁇ ⁇ ⁇ ⁇ Q ⁇ = Q ⁇ = Q ⁇ ⁇ ⁇ ; ; ; (y ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ; ⁇ ; ⁇ ; ; ; ;

<a id="S347"></a>
**Original · PDF p.44:** i（此时已达到精确投影）。
**English:** i (at which point the precise projection (a precise projection has been achieved).

<a id="S348"></a>
**Original · PDF p.44:** (c) 否则：
**English:** (c) Otherwise: Otherwise: Otherwise: Otherwise: Otherwise: Otherwise: Otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) ( (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: otherwise: ( (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (

<a id="S349"></a>
**Original · PDF p.44:** • 构造新的多面体锥Q′ i+1，其H-表示为S 中向量与Q′
**English:** • Construct a new polyc face cone of a new polycer polycocoal cone, which is H-expressed as S-in-ms-in-ms-in vector and Q-Q-in- vector and Q-Q-in-in-S and Q-in-in-mial and Q-Q-in-in-S;

<a id="S350"></a>
**Original · PDF p.44:** i 不等式矩阵的并集。
**English:** i The sum of the various arrays of the different arrays.

<a id="S351"></a>
**Original · PDF p.44:** • 计算Q′ i+1 的V-表示（顶点和生成元）。 • 更新i ←i + 1，重置S ←∅。
**English:** • Calculates the V-express (peak and generation metrs) of Q'i+1 for the calculation of V-express (peak and generation metr) for Q ' i + 1 for the calculation of Q ' i + 1 for the calculation of Q ' i+1 for the ⁇ i + 1 for the calculation of V-express (peak point and generation metr). • Update i ⁇ i ⁇ i + 1 for the replacement of S ⁇ .


<a id="pdf-page-45"></a>
## PDF page 45

<a id="H076"></a>
### 第二章 编码缓存问题的基础理论
**English:** Chapter 2 Basic theory of coded caching

<a id="S352"></a>
**Original · PDF p.45:** 上述算法的核心思想是：通过检查当前逼近多面体的每个极方向，判断是否需要进一步 切割。当存在某个方向使得线性规划的最优值为负时，说明当前逼近还不够精确，需要 添加新的切割平面。这个过程不断重复，直到所有方向都满足非负条件，此时当前逼近 就等于真实投影。 Löhne 等人基于Benson 算法及其对偶变体开发了Bensolve，一个用于求解向量线 性规划（Vector Linear Programs，VLP）的开源软件包，能够计算原问题和对偶问题的 解，特别适用于多目标线性规划（Multiple Objective Linear Programs，MOLP）这一重要 子类。该软件以GNU 线性规划工具包（GLPK）为底层求解器，并提供Octave/MATLAB 工具包Bensolve Tools，支持凸多面体演算等功能。 在性能方面，Bensolve 采用精确有理数运算，避免了浮点运算带来的数值误差，能 够精确刻画多面体的顶点和面结构。与同类软件相比，对于10 个以上目标的问题效率 显著更高，并已成功用于求解15 维信息论中的熵区域等高维优化问题。
**English:** Löhne et al., based on Benson algorithms and their anthropological variants, developed Bensolve, a source software package for the solution vector-line planning tool (GLPK) to solve the problem of the vector-line plan (Vector Linear Programme, VLP) and to provide the Octaver/ tool kit for the optimization of the underlying and the solution of the problem, especially for multi-target line planning ( Ole Objective Linear Programs, ), which is an important category of the multi-face plan ( Linear Programs, ), which is now close to the real project. Löhne et. al., based on Benson algorithms and its avatars and mythograms, a tool for the high-impact control of the high-valued high-valued and high-valued high-valued high-values, which are used to avoid the high-impact-value-string and high-efficiency-efficiency-efficiency-efficient, which is used to avoid the power-efficient-str-ed, which is used to avoid-efficient


<a id="pdf-page-46"></a>
## PDF page 46


<a id="pdf-page-47"></a>
## PDF page 47

<a id="H077"></a>
### 第三章三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="H078"></a>
### 3.1 引言
**English:** 3.1 Introduction

<a id="S353"></a>
**Original · PDF p.47:** 为了缓解高峰时段的网络拥塞问题，研究者对缓存问题进行了广泛研究。其核心思 路是在非高峰时段，将部分可能传输的内容预先存储至用户的本地缓存中。这样，在网 络流量高峰时段用户请求文件时，若该文件或其部分内容已存在于用户的本地缓存中， 则这些预存内容无需在高峰时段再次传输。因此，缓存问题主要分为两个阶段：首先是 放置阶段，即在非高峰时段且未知用户具体需求的情况下，缓存合适的内容；其次是传 输阶段，即在获知用户需求后，中央服务器发送传输信号来满足这些需求。 许多研究致力于优化放置阶段，通常利用文件流行度、历史用户请求数据及统计信 息等设计出更优的本地缓存内容。例如，分层协作缓存算法[42]、利用访问统计的网络缓 存技术[43] 等。这些算法取得了一定的本地缓存增益。随后，Maddah-Ali 与Niesen 提出 了编码缓存问题模型[10]，该模型通过精心设计，使得单一的编码传输信号能在传输阶 段同时满足多个用户的需求。由于这种多播特性，编码缓存方法能够实现本地缓存增益 与全局缓存增益的协同优化。 具体而言，在文献[10] 提出并研究的编码缓存问题中，存在一个中央服务器，可访 问N 个大小相等的文件。系统中有K 个用户，每个用户拥有足够存储M 个文件的缓 存。在传输阶段，服务器与用户之间通过无噪声广播信道连接。 在编码缓存问题的研究中，系统参数的异构性受到广泛关注。目前已有多种同构或 部分异构情形得到深入研究：N = 3、K = 3 且文件大小与缓存容量均同构的情形[44]； 任意N 且文件大小与缓存容量均同构的情形[45]；K = 2 且文件大小同构但缓存容量异 构的情形[45]；以及N = 2、K = 2 的完全异构情形[31]。本文将在文献[31] 的基础上，进 一步研究N = 3、K = 2 完全异构编码缓存问题的精确容量刻画。为了解决该问题，本 文将编码缓存问题等价转化为网络编码问题。研究者指出，网络编码问题的速率区域可 通过熵域进行刻画[46]。由于当随机变量数量较多时，熵域难以精确完整的表征，本文采 用熵域的香农外边界[47] 作为替代。香农外边界主要体现了相关随机变量的联合熵所必 须满足的香农型不等式。 本文求解所采用的数学模型涉及高维多面体的投影计算[48]，其目标在于研究高维 多面体在特定维度上的几何形态。多面体的投影计算可等价转化为多目标线性规划问 题[49]。针对本文中的大规模多目标线性规划问题，最为高效的求解算法为Benson 算 法[50]。基于该算法，可以确定所研究问题对应的高维多面锥体的生成元（即描述该锥体 的基本方向向量）[51]，以及对应于这些生成元的紧致不等式。此外，本文还将对这些生 成元的可达性及相应不等式的正确性提供严格证明。
**English:** In order to alleviate the problem of web congestion during peak periods, researchers have conducted extensive studies of the buffer problem. The core thinking is that the route is to pre-store part of the possible transfer during non-peak periods, pre-storage into the user’s local cache. Thus, when users request documents at the peak time of network traffic peak periods, when the user requests documents, or parts of them, are already in the user’s local cache, the presk content need not be retransmitted during peak periods. Thus, the cache problem is divided into two phases: first, the placement phase, where the right content is to be stored during the non-peak periods, when the specific needs of the unknown user are not at the peak times and when the specific needs of the user are not known; second, the delivery phase, when the central server sends transmission signals to meet those needs after the user needs are known; many studies are devoted to optimizing the storage phase, often using local caches, historical user requests and statistical messages. In particular, among the code caches raised and studied in the literature , there is a central server that can access N-size and equal-size files. There are K-users in the system, each user has enough M-files to store the cache. During the delivery phase, the server and user are connected via noiseless broadcast-blessless radio broadcasting. In the study of code caches, the hetho-isomers of system parameters are widely concerned about the hetho-isomeric properties of the code cache parameters. There is a number of different or partial assomeric scenarios that have been studied in depth: , , , and the complete variant of the files and the capacity to store. , which is arbitrary N and the file sizes and storage capacity are identical, are available. The X-X-X-X-X-X-X-X-X-X-X-ray code for the X-ray of the network to study the question of the exact value of the network The mathematical model used to solve the problem with the large multi-target linear planning problem in this paper is the most efficient method of resolution, the most efficient method of settling the Benson algorithm . Based on this algorithm, it is possible to determine the size of the high-dimensional multi-faced cone (i.e. to describe the fundamental direction of the cone) to which the problem is corresponding. The exact rationale of these meta-dimensional issues can also be shown in the correct manner. The exactness of these meta-data-based features is also to be demonstrated.


<a id="pdf-page-48"></a>
## PDF page 48

<a id="C003"></a>
**Source caption · PDF p.48:** 图3-1 N = 3 个文件和K = 2 个用户的异构编码缓存系统
**English caption:** Figure 3-1 Heterogeneous coded caching system with N = 3 files and K = 2 users

![Figure F002, PDF p.48](assets/figures/fig-3-1.png)

Figure labels are preserved in the original crop; the caption translation is supplied above.

<a id="S354"></a>
**Original · PDF p.48:** 文献[31] 研究了N = 2、K = 2 的完全异构情形，涉及四种不同的请求组合。作者 依据文件大小与缓存容量之间的大小关系对各种情形进行了分类讨论，通过分析不同条 件下的紧致不等式，推导出各情形下峰值传输速率下界的表达式。本文在此基础上将问 题推广至N = 3、K = 2 的完全异构情形。由于在三文件情形下直接按文件大小分类讨 论过于繁琐，本文转而直接求解问题对应的高维多面锥体的生成元，随后构造各生成元 对应的编码方案，并通过对生成元进行线性组合来构建一般情形下的编码方案。
**English:** The authors have discussed the various scenarios in a breakdown by the size of the document size and the relation to the C, and have discussed the scenarios in a discussion of the circumstances, and then, by analysing the tight variations under different articles, to derive the expression below the transmission rate of peak transmission rates in each scenario. On this basis, the paper expands the question to the complete hethography of N = 3, , which is the basis for extending the question to the complete hethography of N = 3, . As the classification by document size and size is too cumbersome in three document situations, the paper is trans-tabsed directly to the question the size of the high-dimensional multi-faced multi-faced cone generation met by direct resolution of the problem, the resulting meta-generated meta-my coding options are then constructed, and the generic encoding options are constructed by line-lined combinations of the generation met.

<a id="H079"></a>
### 3.2 系统模型
**English:** 3.2 System model

<a id="S355"></a>
**Original · PDF p.48:** 本文研究了文件大小异构且用户缓存容量异构的中心化编码缓存问题，同构情形下 的研究由Maddah-Ali 与Niesen 开创[10]。本章重点关注图3-1 所示的包含N = 3 个文件 与K = 2 个用户的场景。在该编码缓存网络模型中，存在一个中央服务器，可访问三个 独立文件，分别记为W1、W2 和W3，其大小分别为F1、F2 和F3，即：
**English:** This paper examines the centralization of the encomination cache of document size and sisis of the size of the document and user-cache capacity assomers of the user 's buffer capacity, where the study was created by -Ali and Nisen to . This chapter focuses on scenarios with N=3 files and K=2 with K=2 users, as shown in figure 3-1. In this code cache network model, there is a central server with access to three separate files, which are W1, W2 and W3, with F1, F2 and F3, the sizes of F1, F2 and F3, the sizes of F1, F2 and F3, the sizes of F1, F2 and F3, the sizes of F1, F3 and F3, respectively, respectively, in the code cache network model. In the code network model, there is a central server that can access three separate files, which are W1, W2 and W3, the sizes F1, F1, F2 and F3, F

<a id="E083"></a>
**Equation E083 · PDF p.48 · low confidence**

**Original source text:** H(Wn) = Fn, n = 1, 2, 3 (3.1)

![Original equation E083](assets/equations/E083.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E084"></a>
**Equation E084 · PDF p.48 · low confidence**

**Original source text:** H(W1, W2, W3) = H(W1) + H(W2) + H(W3) (3.2)

![Original equation E084](assets/equations/E084.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S356"></a>
**Original · PDF p.48:** 中央服务器通过一条共享的无差错链路连接到两个用户。每个用户k 配备一个独立的本 地缓存Zk，缓存容量为Mk（k = 1, 2）。 整个编码缓存过程分为两个阶段：放置阶段和传输阶段。放置阶段发生在非高峰时 段，此时服务器不知道用户在高峰时段将请求哪些文件。 因此，在放置阶段，中央服务器通过放置函数ϕk 填充用户k 的缓存内容Zk，该函 数是关于文件内容的确定函数，即：
**English:** Central server connects two users to two users via a shared no-b-a-a-a-b-a- error-free link. Each user k is left with an independent local cache of Zk with an independent primary cache of Zk, with a cache capacity of Mk (k = 1, 2). The entire code cache is divided into two phases: the placement phase and the delivery phase. The placement phase occurs during non-peak periods. The server does not know what files the user will request during peak periods when the placement phase occurs. Thus, during the placement phase, the central server fills the user k 's k cache content Zk by placing a function k, which is the function for determining the content of the document, which is the determining function for the content of the document, i. e.: Zk. Zk. Zk. At the placement stage, the central server fills the user k 's k 's cache content at the central server by placing a function k, which is the function for determining the content of the document, i.: The function:

<a id="E085"></a>
**Equation E085 · PDF p.48 · low confidence**

**Original source text:** Zk = ϕk(W1, W2, W3), k = 1, 2. (3.3)

![Original equation E085](assets/equations/E085.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-49"></a>
## PDF page 49

<a id="H080"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S357"></a>
**Original · PDF p.49:** 由于用户k 的缓存容量为Mk，需满足：
**English:** Since the cache capacity of user k 's user k has a K Mk-cake capacity of Mk, it needs to be satisfied: The requirement to satisfy::

<a id="E086"></a>
**Equation E086 · PDF p.49 · low confidence**

**Original source text:** H(Zk) ≤Mk, k = 1, 2 (3.4)

![Original equation E086](assets/equations/E086.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S358"></a>
**Original · PDF p.49:** 在高峰时段执行的传输阶段，每个用户向中央服务器请求一个文件。用dk 表示用 户k 所请求文件的索引（例如d1 = 2 表示用户1 请求文件W2）。将K 个用户的请求组 合定义为一个需求向量，记为d，即d = (d1, d2, . . . , dK)。对于N = 3、K = 2 的系统， d 共有(1, 1), (1, 2), (1, 3), (2, 1), (2, 2), (2, 3), (3, 1), (3, 2), (3, 3) 九种情况。 中央服务器收到需求d 后，通过传输编码函数ψd 生成一个传输信号Xd，该函数是 关于文件内容的确定函数，即：
**English:** At the transmission stage performed during peak periods, each user requests a file to the central server. The dk indicates the index of the requested file requested by household k using householdk (e. d1 = 2 for the user 1 request file W2). The request group of K-user groups of K-user is defined by the user 1 request file W2 for user 1 request file W2. For the transfer stage performed during peak periods, each user requests a file to the central server. For N = 3, , d has a common system (1, 1) 1, 2, (1, 2, 2, 2, 2, 2, 2, 2, 2, 2, 3, 3, 1, 3, 3, 3, 2, 3, 2, 3, 3, 3, 3, 3, 3, 3) nine scenarios. After the central server has received the requestd, a transmission signal Xd is generated through the transmission code function Xd system, which is the defined function for the content of the document, i.e., the document content, i.e., the document content, i. : : 2, 3, 1, 1, 1, 1, 3, 3, 2, 2, 2, 2, 3, 2, 3, 2, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, and 9, 9, 9), nine scenarios. nine scenarios. After the

<a id="E087"></a>
**Equation E087 · PDF p.49 · low confidence**

**Original source text:** Xd = ψd(W1, W2, W3), d ∈[1 : 3]2 (3.5)

![Original equation E087](assets/equations/E087.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S359"></a>
**Original · PDF p.49:** 信号Xd 随后通过共享的无差错链路广播给用户。定义Rd 为发送信号Xd 所需的传输速 率，即：
**English:** The signal Xd then broadcasts to the user via a shared no-B error and no-b-and-a bugless link to the user. Defines the transmission speed rate that Red needs to send the signal Xd for Rd to send the signal Xd, which is: the rate of transmission speed required to send the signal Xd, which is: the rate of transmission speed required to send the signal Xd, which is: i.e.: the rate of transmission speed required to send the signal Xd, which is: i.e.: the rate of transmission speed required to send the signal Xd, which is: the rate of the transmission speed rate required to send the signal Xd, which means::

<a id="E088"></a>
**Equation E088 · PDF p.49 · low confidence**

**Original source text:** H(Xd) = Rd, d ∈[1 : 3]2 (3.6)

![Original equation E088](assets/equations/E088.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S360"></a>
**Original · PDF p.49:** 最后，每个用户k 可以根据其缓存内容Zk 和接收到的传输信号Xd 重构其请求的 文件Wdk，即：
**English:** Finally, each user k can finally re-construwk, which is the file Wdk, i:: (i:: Wdk: that: Each user k can re-construwwk, the file that re-construt its requested request, based on its cache content Zk and the document that receives the transmission signal Xd of the received transmission signal Xd, which can re-constru its requested file Wdk, i. e.:: that:

<a id="E089"></a>
**Equation E089 · PDF p.49 · low confidence**

**Original source text:** H(Wdk|Zk, Xd) = 0, k = 1, 2 (3.7)

![Original equation E089](assets/equations/E089.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S361"></a>
**Original · PDF p.49:** 对于该N = 3、K = 2 编码缓存模型的传输阶段，本文关注以下九维传输速率向量：
**English:** For the delivery phase of the transfer phase of the N = 3, coded cache model for the N = 3, code cache model, the following nine-dimensional transmission rate vector vectors of the following nine-dimensional transmission speed rate vectors are of concern: the following nine-dimensional nine-dimensional transmission rate vector: the following nine-dimensional transmission rate vector: the following nine-dimensional transmission rate vector: the following nine-dimensional transmission rate vector: the following nine-dimensional transmission vector: the following 9-dimensional transmission rate vector: the following concerns for the transmission stage of the transfer stage of the N = 3 coded cache model for the code cache model for the pass of the N = 3, Z X code cache model at the following 9-dimensional nine-dimensional 9-dimensional transmission rate vector: the following 9-dimensional transmission rate vector: the following concern for the following present paper this document is concerned about the transmission stage of the transfer phase of the N = 3, 3 and Z = 3 and Z

<a id="S362"></a>
**Original · PDF p.49:** R = (R(1,1), R(1,2), R(1,3), R(2,1), R(2,2), R(2,3), R(3,1), R(3,2), R(3,3))
**English:** R = (R(1,1), R(1,2), R(1,3), R(2,1), R(2,2), R(2,3), R(3,1), R(3,2), R(3,3))

<a id="S363"></a>
**Original · PDF p.49:** 其中下标(d1, d2) 表示需求向量d = (d1, d2)。若存在函数(ϕ1, ϕ2, {ψd}d∈[1:3]2)，使得(3.4)、 (3.6)和(3.7)均成立，则称该九维向量是可实现的。所有可实现的九维速率向量的集合称为 每请求容量区域（Per-Request Capacity Region，PRCR）[31]，它是参数(F1, F2, F3, M1, M2) 的函数。如文献[31] 所述，PRCR 精确刻画了同时处理多个不同用户请求所需的最优权 衡，是编码缓存问题中对传输速率的最全面刻画。 在文献[31] 中，作者考虑了包含两个文件和两个用户的缓存问题，由此产生四种 不同的请求组合。他们根据四个变量间的大小关系对不同的场景进行分类：文件大小 F1, F2 和用户缓存容量M1, M2。通过分析不同条件下的严格不等式，他们推导出了各种 情况下PRCR 下界的表达式。 然而，本文研究的是N = 3 个文件与K = 2 个用户的编码缓存问题。刻画三个文 件大小F1, F2, F3 与两个用户缓存容量M1, M2 之间的数值关系带来了显著的分析挑战。 与N = 2 的情形相比，参数间数值关系的组合数目急剧增长，使得容量界限的推导变得 极其复杂。由于无法通过基于分类的推导直接计算PRCR，需要采用另一种易于处理的 方法来刻画速率区域。
**English:** The following markers (d1, d2) indicate that the required vector dd1 (d1, d2) indicates that the nine-dimensional vector is achievable. All achievable nine-dimensional vectors are called the required vectors (d1, d2). If there are functions ( ⁇ 1, ⁇ 2, {radd}d ⁇ d ⁇ d ⁇ [1:3]2), which make , (3.6) , and X), the function ( and ). The combination of all nine-dimensional vectors is called the most optimal checks and checks for requests from a variety of users, which are the most comprehensive illustrations of transmission rates for each request capacity problem. In the literature , the user, which is the functiond a combination of two storage units of two different K-use-of-m2-of-use-m2-sizes. Four-of-use-of The construction of the numerical relationship between three document sizes and F1, F2, F3, and two user cache capacity M1, M2, F3 and two user cache capacity M1, M2 has presented significant analytical challenges. The combination of the value relationship between parameters has grown sharply in combinations, in contrast to N = 2, a sharp increase in the number of combinations of numerical relationships between parameters compared with the N = 2, making the transmission of the capacity limits extremely complex, and the extrapolation of the capacity limits extremely complicated. Since the PRCR cannot be directly calculated directly by way of a classification-based deduction.


<a id="pdf-page-50"></a>
## PDF page 50

<a id="S364"></a>
**Original · PDF p.50:** 本文采用的求解方式是：不固定(F1, F2, F3, M1, M2) 这五个参数分别求解九维的 PRCR，而是直接求解所有可达的(F1, F2, F3, M1, M2, R(1,1), R(1,2), R(1,3), R(2,1), R(2,2), R(2,3), R(3,1), R(3,2), R(3,3)) 元组构成的十四维区域Cconv
**English:** The method of resolution used in this paper is found by: immodified (F1, F2, F3, F3, M1, M2), which are nine-dimensional PRCRs for each of the five parameters (F1, F3, F3, M2, M2) and direct PRCRs for each nine-dimensional PRCR for each of the five parameters, but all available (F1, F2, F3, F3, M1, M2, M2, R(1, 1), R(1, 1, R(1, 1, 3, R(1, R(2, 2), R(2, R(2, 2), R(2, R(2, R(2,3), R(2,3, R(3, 1), R(3, R(3, 2), R(3, 2), R(3, 2, R(3), R(3, R(3), R(3), R(3), R(3), R(3), R(3), the 14D cluster of Cconvvv) Ccc, of the 14D area Cconv, of the 14-D area Ccon, 3 (3) 3))

<a id="H081"></a>
### 14 。该区域在几何上对应一个高维多面锥
**English:** 14. The region corresponds geometrically and geometrically to a high-dimensional multi-face-face-codic multi-face-codic cone of a high dimension multi-face-coeded cone of multiple-face-coed cone. The region corresponds geometric geometricly to a high-dimensional geo-cometric geo-cocot of a high-dimensional multi-face-co-co-coed poly-coeded conic cone of a high dimension of high-dimensional multi-face-co-code-coed conic cone. The region corresponds to a high-dimensional multi-face-co-coyed cone con conic of the region.

<a id="S365"></a>
**Original · PDF p.50:** 体，可通过H-表示（一组线性不等式）或V-表示（一组生成元的非负线性组合）两种 等价方式刻画。本文首先从香农型不等式及编码缓存问题的固有约束出发，推导出一组 刻画该问题的紧致逆定理不等式，构建该锥体的H-表示；随后利用cddlib 工具的面点 转换算法，将H-表示转换为V-表示，求出该锥体的全部生成元；最后对每条生成元显 式构造满足所有约束的编码方案，证明这些生成元均是可实现的，从而完整刻画了该问 题所有可达的文件大小、缓存容量与传输速率的组合权衡。
**English:** This text first begins with the inherent constraints of the Shannono-nono-type variable variant and code-coded cache problem, and then begins with a set of hard-reversed theores of the problem, which is designed to construct H-expressed for the cone, and then uses the face of the cdddlib tool to convert H-e-e-e-e-e-e-e-e-e-e-to-V-to the full generation element of the cone-to the cone-to the full generation element, using the face of the cdddlib tool to convert the H-e-to V-to the face of the Cdddlib tool to the face algorithm, to the full scale of all the available document sizes, the buffer capacity and the transmission rate. The final encoding formula for each of the generation of met all constraints by the meta-contone-to-ming of each element is modable, proving that these generation elements are achievable, and thus a complete encsm of all the range sizes, the buffer capacity and the transmission rate.

<a id="H082"></a>
### 3.3 用于描述三文件两用户模型的多面锥体的紧致不等式
**English:** 3.3 用于描述three files and two users模型的多面锥体的紧致不等式

<a id="S366"></a>
**Original · PDF p.50:** 本节首先列举去对称化后的不等式组并概述证明策略。完整的证明过程较长，以保 持叙述流畅，详细推导过程置于附录第3.A节中。随后介绍编码缓存问题的文件索引对 称性与用户索引对称性，并利用该对称性将所列举的不等式扩展为完整的不等式组，从 而得到Cconv
**English:** This section begins by listing the different groups that follow de-symization, and outlines the supporting strategy. The complete certification process is long to ensure a smooth narrative flow with a good narrative flow, with detailed delineation being placed in section 3.A of the appendix to section 3.A. The detailed delineation process is placed in section 3.A. The document index that then presents the encoded cache problem is then presented in the document index of the code cache problem, sym symss with the user index, and uses the symsyms that expand the listed variations to full synimsa to complete synx groups, from which Cconvv obtained Cconv has Cconvv. Cconv to obtain Cconv, which uses the syms, which expand the syms with the sys with the sy sys with the various groups, which

<a id="S367"></a>
**Original · PDF p.50:** 14 的H-表示。最后，通过cddlib 的面点转换算法即可得到Cconv
**English:** H- expression of 14 H-express. Finally, Cconvvvvv is obtained by the Cconvvvvsconsyncs at cdddlib's facepoint conversion algorithm algorithms with cddlib's face point conversion algorithms. Finally, Cconvvvvv can be obtained from Ccon. H-s-express of 14.

<a id="H083"></a>
### 14 的V-表示，即
**English:** V-in V- expression, i.e., V- expression, i. of 14;

<a id="S368"></a>
**Original · PDF p.50:** 该多面体锥的全部生成元。
**English:** The multi-c face-all-generated meta-total all of the generation meta-e the full-generation meta-e all of the full-generation meta-e. The polyceral cones is the full-generation meta-e all of the entire generation meta-e.

<a id="H084"></a>
### 3.3.1 去对称后的不等式组
**English:** 3.3.3.1 3.3.3.3.1 3.3.3.3.1 Dislated and variable hete after-op sysysysyde-and-after-syssyssysy and after-the-sysy to the heted hed after-sy to the hete after-the-syss to the hets after-sy to the hets of the het-after-after-a-sy to the heess after-sy to the heesss-after-and-after-to-the-sssss to the hee-to-after-to-the-sy to-and-after-to-the-sy to 3.33.1 3.33.1.3.1. 3.3. 3.3.1 after 3.3.1 after 3.3.1 after 3.3.1 after-the-sy to-sy to the st-after-after-the-sy to the st-after-after-the-se after-the-ssed after-the-the-the-the-the-s-to-the-to-the-the

<a id="S369"></a>
**Original · PDF p.50:** 本节证明由以下86 个不等式组成的不等式组。
**English:** This section demonstrates that there are 86 different and different groups of different types consisting of 86 different and different groups, as follows 86 different and different groups. This section is evidence. This section shows that there are 86 different and different groups of the following: 86 different and different groups.

<a id="E090"></a>
**Equation E090 · PDF p.50 · low confidence**

**Original source text:** M2 + R(1,1) ≥F1 (3.8)

![Original equation E090](assets/equations/E090.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E091"></a>
**Equation E091 · PDF p.50 · low confidence**

**Original source text:** M2 + R(3,1) ≥F1 (3.9)

![Original equation E091](assets/equations/E091.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E092"></a>
**Equation E092 · PDF p.50 · low confidence**

**Original source text:** M1 + M2 + R(2,1) ≥F1 + F2 (3.10)

![Original equation E092](assets/equations/E092.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E093"></a>
**Equation E093 · PDF p.50 · low confidence**

**Original source text:** M2 + R(1,1) + R(2,2) ≥F1 + F2 (3.11)

![Original equation E093](assets/equations/E093.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E094"></a>
**Equation E094 · PDF p.50 · low confidence**

**Original source text:** M2 + R(1,2) + R(2,1) ≥F1 + F2 (3.12)

![Original equation E094](assets/equations/E094.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E095"></a>
**Equation E095 · PDF p.50 · low confidence**

**Original source text:** M2 + R(2,1) + R(2,2) ≥F1 + F2 (3.13)

![Original equation E095](assets/equations/E095.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E096"></a>
**Equation E096 · PDF p.50 · low confidence**

**Original source text:** M2 + R(2,1) + R(3,2) ≥F1 + F2 (3.14)

![Original equation E096](assets/equations/E096.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E097"></a>
**Equation E097 · PDF p.50 · low confidence**

**Original source text:** M2 + R(3,1) + R(2,2) ≥F1 + F2 (3.15)

![Original equation E097](assets/equations/E097.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E098"></a>
**Equation E098 · PDF p.50 · low confidence**

**Original source text:** M2 + R(3,1) + R(3,2) ≥F1 + F2 (3.16)

![Original equation E098](assets/equations/E098.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E099"></a>
**Equation E099 · PDF p.50 · low confidence**

**Original source text:** M2 + R(1,1) + R(2,2) + R(3,3) ≥F1 + F2 + F3 (3.17)

![Original equation E099](assets/equations/E099.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E100"></a>
**Equation E100 · PDF p.50 · low confidence**

**Original source text:** M2 + R(1,3) + R(2,1) + R(3,2) ≥F1 + F2 + F3 (3.18)

![Original equation E100](assets/equations/E100.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E101"></a>
**Equation E101 · PDF p.50 · low confidence**

**Original source text:** M2 + R(1,3) + R(2,2) + R(3,1) ≥F1 + F2 + F3 (3.19)

![Original equation E101](assets/equations/E101.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E102"></a>
**Equation E102 · PDF p.50 · low confidence**

**Original source text:** M2 + R(2,2) + R(2,3) + R(3,1) ≥F1 + F2 + F3 (3.20)

![Original equation E102](assets/equations/E102.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E103"></a>
**Equation E103 · PDF p.50 · low confidence**

**Original source text:** M2 + R(2,2) + R(3,1) + R(3,3) ≥F1 + F2 + F3 (3.21)

![Original equation E103](assets/equations/E103.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-51"></a>
## PDF page 51

<a id="H085"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="E104"></a>
**Equation E104 · PDF p.51 · low confidence**

**Original source text:** M2 + R(2,3) + R(3,1) + R(3,2) ≥F1 + F2 + F3 (3.22)

![Original equation E104](assets/equations/E104.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E105"></a>
**Equation E105 · PDF p.51 · low confidence**

**Original source text:** M2 + R(3,1) + R(3,2) + R(3,3) ≥F1 + F2 + F3 (3.23)

![Original equation E105](assets/equations/E105.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E106"></a>
**Equation E106 · PDF p.51 · low confidence**

**Original source text:** M1 + M2 + R(1,1) + R(2,1) ≥2F1 + F2 (3.24)

![Original equation E106](assets/equations/E106.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E107"></a>
**Equation E107 · PDF p.51 · low confidence**

**Original source text:** M1 + M2 + R(1,2) + R(2,1) ≥2F1 + F2 (3.25)

![Original equation E107](assets/equations/E107.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E108"></a>
**Equation E108 · PDF p.51 · low confidence**

**Original source text:** M1 + 2M2 + R(2,1) + R(3,1) ≥2F1 + F2 + F3 (3.26)

![Original equation E108](assets/equations/E108.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E109"></a>
**Equation E109 · PDF p.51 · low confidence**

**Original source text:** M1 + M2 + 2R(1,1) + R(3,2) ≥2F1 + F2 + F3 (3.27)

![Original equation E109](assets/equations/E109.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E110"></a>
**Equation E110 · PDF p.51 · low confidence**

**Original source text:** M1 + M2 + R(1,3) + R(2,1) ≥2F1 + F2 + F3 (3.28)

![Original equation E110](assets/equations/E110.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S370"></a>
**Original · PDF p.51:** M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3

<a id="E111"></a>
**Equation E111 · PDF p.51 · low confidence**

**Original source text:** (3.29)

![Original equation E111](assets/equations/E111.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S371"></a>
**Original · PDF p.51:** M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3

<a id="E112"></a>
**Equation E112 · PDF p.51 · low confidence**

**Original source text:** (3.30)

![Original equation E112](assets/equations/E112.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S372"></a>
**Original · PDF p.51:** M1 + M2 + R(1,1) + 2R(2,2) + R(3,1) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,1) + 2R(2,2) + R(3,1) ≥2F1 + 2F2 + F3

<a id="E113"></a>
**Equation E113 · PDF p.51 · low confidence**

**Original source text:** (3.31)

![Original equation E113](assets/equations/E113.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S373"></a>
**Original · PDF p.51:** M1 + M2 + R(1,1) + R(2,2) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,1) + R(2,2) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3

<a id="E114"></a>
**Equation E114 · PDF p.51 · low confidence**

**Original source text:** (3.32)

![Original equation E114](assets/equations/E114.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S374"></a>
**Original · PDF p.51:** M1 + M2 + R(1,1) + R(2,2) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,1) + R(2,2) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3

<a id="E115"></a>
**Equation E115 · PDF p.51 · low confidence**

**Original source text:** (3.33)

![Original equation E115](assets/equations/E115.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S375"></a>
**Original · PDF p.51:** M1 + M2 + R(1,2) + 2R(2,1) + R(3,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,2) + 2R(2,1) + R(3,2) ≥2F1 + 2F2 + F3

<a id="E116"></a>
**Equation E116 · PDF p.51 · low confidence**

**Original source text:** (3.34)

![Original equation E116](assets/equations/E116.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S376"></a>
**Original · PDF p.51:** M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3

<a id="E117"></a>
**Equation E117 · PDF p.51 · low confidence**

**Original source text:** (3.35)

![Original equation E117](assets/equations/E117.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S377"></a>
**Original · PDF p.51:** M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3

<a id="E118"></a>
**Equation E118 · PDF p.51 · low confidence**

**Original source text:** (3.36)

![Original equation E118](assets/equations/E118.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S378"></a>
**Original · PDF p.51:** M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3

<a id="E119"></a>
**Equation E119 · PDF p.51 · low confidence**

**Original source text:** (3.37)

![Original equation E119](assets/equations/E119.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S379"></a>
**Original · PDF p.51:** M1 + M2 + R(1,2) + R(2,1) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,2) + R(2,1) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3

<a id="E120"></a>
**Equation E120 · PDF p.51 · low confidence**

**Original source text:** (3.38)

![Original equation E120](assets/equations/E120.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S380"></a>
**Original · PDF p.51:** M1 + M2 + R(1,3) + 2R(2,1) + R(2,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,3) + 2R(2,1) + R(2,2) ≥2F1 + 2F2 + F3

<a id="E121"></a>
**Equation E121 · PDF p.51 · low confidence**

**Original source text:** (3.39)

![Original equation E121](assets/equations/E121.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S381"></a>
**Original · PDF p.51:** M1 + M2 + R(1,3) + 2R(2,1) + R(3,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,3) + 2R(2,1) + R(3,2) ≥2F1 + 2F2 + F3

<a id="E122"></a>
**Equation E122 · PDF p.51 · low confidence**

**Original source text:** (3.40)

![Original equation E122](assets/equations/E122.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S382"></a>
**Original · PDF p.51:** M1 + M2 + R(1,3) + R(2,1) + 2R(2,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,3) + R(2,1) + 2R(2,2) ≥2F1 + 2F2 + F3

<a id="E123"></a>
**Equation E123 · PDF p.51 · low confidence**

**Original source text:** (3.41)

![Original equation E123](assets/equations/E123.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-52"></a>
## PDF page 52

<a id="S383"></a>
**Original · PDF p.52:** M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3

<a id="E124"></a>
**Equation E124 · PDF p.52 · low confidence**

**Original source text:** (3.42)

![Original equation E124](assets/equations/E124.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S384"></a>
**Original · PDF p.52:** M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3

<a id="E125"></a>
**Equation E125 · PDF p.52 · low confidence**

**Original source text:** (3.43)

![Original equation E125](assets/equations/E125.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S385"></a>
**Original · PDF p.52:** M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3

<a id="E126"></a>
**Equation E126 · PDF p.52 · low confidence**

**Original source text:** (3.44)

![Original equation E126](assets/equations/E126.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S386"></a>
**Original · PDF p.52:** M1 + M2 + R(1,3) + R(2,1) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,3) + R(2,1) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3

<a id="E127"></a>
**Equation E127 · PDF p.52 · low confidence**

**Original source text:** (3.45)

![Original equation E127](assets/equations/E127.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S387"></a>
**Original · PDF p.52:** M1 + M2 + R(1,3) + 2R(2,2) + R(3,1) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,3) + 2R(2,2) + R(3,1) ≥2F1 + 2F2 + F3

<a id="E128"></a>
**Equation E128 · PDF p.52 · low confidence**

**Original source text:** (3.46)

![Original equation E128](assets/equations/E128.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S388"></a>
**Original · PDF p.52:** M1 + M2 + R(1,3) + R(2,2) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,3) + R(2,2) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3

<a id="E129"></a>
**Equation E129 · PDF p.52 · low confidence**

**Original source text:** (3.47)

![Original equation E129](assets/equations/E129.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S389"></a>
**Original · PDF p.52:** M1 + M2 + R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3

<a id="E130"></a>
**Equation E130 · PDF p.52 · low confidence**

**Original source text:** (3.48)

![Original equation E130](assets/equations/E130.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E131"></a>
**Equation E131 · PDF p.52 · low confidence**

**Original source text:** M1 + 2M2 + R(1,1) + R(2,1) + R(3,1) ≥3F1 + F2 + F3 (3.49)

![Original equation E131](assets/equations/E131.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S390"></a>
**Original · PDF p.52:** M1 + 2M2 + 2R(1,1) + R(1,2) + R(3,2) ≥3F1 + 2F2 + F3
**English:** M1 + 2M2 + 2R(1,1) + R(1,2) + R(3,2) ≥3F1 + 2F2 + F3

<a id="E132"></a>
**Equation E132 · PDF p.52 · low confidence**

**Original source text:** (3.50)

![Original equation E132](assets/equations/E132.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S391"></a>
**Original · PDF p.52:** M1 + 2M2 + 2R(1,1) + R(2,1) + R(3,2) ≥3F1 + 2F2 + F3
**English:** M1 + 2M2 + 2R(1,1) + R(2,1) + R(3,2) ≥3F1 + 2F2 + F3

<a id="E133"></a>
**Equation E133 · PDF p.52 · low confidence**

**Original source text:** (3.51)

![Original equation E133](assets/equations/E133.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S392"></a>
**Original · PDF p.52:** M1 + 2M2 + R(1,1) + R(1,2) + R(2,1) + R(3,1) ≥3F1 + 2F2 + F3
**English:** M1 + 2M2 + R(1,1) + R(1,2) + R(2,1) + R(3,1) ≥3F1 + 2F2 + F3

<a id="E134"></a>
**Equation E134 · PDF p.52 · low confidence**

**Original source text:** (3.52)

![Original equation E134](assets/equations/E134.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S393"></a>
**Original · PDF p.52:** M1 + 2M2 + R(1,1) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + F3
**English:** M1 + 2M2 + R(1,1) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + F3

<a id="E135"></a>
**Equation E135 · PDF p.52 · low confidence**

**Original source text:** (3.53)

![Original equation E135](assets/equations/E135.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S394"></a>
**Original · PDF p.52:** M1 + 2M2 + R(1,1) + R(2,1) + R(2,2) + R(3,1) ≥3F1 + 2F2 + F3
**English:** M1 + 2M2 + R(1,1) + R(2,1) + R(2,2) + R(3,1) ≥3F1 + 2F2 + F3

<a id="E136"></a>
**Equation E136 · PDF p.52 · low confidence**

**Original source text:** (3.54)

![Original equation E136](assets/equations/E136.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S395"></a>
**Original · PDF p.52:** M1 + 2M2 + R(1,2) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + F3
**English:** M1 + 2M2 + R(1,2) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + F3

<a id="E137"></a>
**Equation E137 · PDF p.52 · low confidence**

**Original source text:** (3.55)

![Original equation E137](assets/equations/E137.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S396"></a>
**Original · PDF p.52:** M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(3,2) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(3,2) ≥3F1 + 2F2 + 2F3

<a id="E138"></a>
**Equation E138 · PDF p.52 · low confidence**

**Original source text:** (3.56)

![Original equation E138](assets/equations/E138.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S397"></a>
**Original · PDF p.52:** M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3

<a id="E139"></a>
**Equation E139 · PDF p.52 · low confidence**

**Original source text:** (3.57)

![Original equation E139](assets/equations/E139.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S398"></a>
**Original · PDF p.52:** M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,2) + R(2,3) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,2) + R(2,3) ≥3F1 + 2F2 + 2F3

<a id="E140"></a>
**Equation E140 · PDF p.52 · low confidence**

**Original source text:** (3.58)

![Original equation E140](assets/equations/E140.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-53"></a>
## PDF page 53

<a id="H086"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S399"></a>
**Original · PDF p.53:** M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3

<a id="E141"></a>
**Equation E141 · PDF p.53 · low confidence**

**Original source text:** (3.59)

![Original equation E141](assets/equations/E141.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S400"></a>
**Original · PDF p.53:** M1 + 2M2 + 2R(1,1) + R(2,2) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + 2R(1,1) + R(2,2) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3

<a id="E142"></a>
**Equation E142 · PDF p.53 · low confidence**

**Original source text:** (3.60)

![Original equation E142](assets/equations/E142.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S401"></a>
**Original · PDF p.53:** M1 + 2M2 + 2R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + 2R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3

<a id="E143"></a>
**Equation E143 · PDF p.53 · low confidence**

**Original source text:** (3.61)

![Original equation E143](assets/equations/E143.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S402"></a>
**Original · PDF p.53:** M1 + 2M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥3F1 + 2F2 + 2F3

<a id="E144"></a>
**Equation E144 · PDF p.53 · low confidence**

**Original source text:** (3.62)

![Original equation E144](assets/equations/E144.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S403"></a>
**Original · PDF p.53:** M1 + 2M2 + R(1,1) + R(1,3) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + R(1,1) + R(1,3) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3

<a id="E145"></a>
**Equation E145 · PDF p.53 · low confidence**

**Original source text:** (3.63)

![Original equation E145](assets/equations/E145.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S404"></a>
**Original · PDF p.53:** M1 + 2M2 + R(1,1) + R(1,3) + R(2,1) + R(2,2) + R(3,1) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + R(1,1) + R(1,3) + R(2,1) + R(2,2) + R(3,1) ≥3F1 + 2F2 + 2F3

<a id="E146"></a>
**Equation E146 · PDF p.53 · low confidence**

**Original source text:** (3.64)

![Original equation E146](assets/equations/E146.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S405"></a>
**Original · PDF p.53:** M1 + 2M2 + R(1,1) + R(2,1) + R(2,2) + R(3,1) + R(3,3) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + R(1,1) + R(2,1) + R(2,2) + R(3,1) + R(3,3) ≥3F1 + 2F2 + 2F3

<a id="E147"></a>
**Equation E147 · PDF p.53 · low confidence**

**Original source text:** (3.65)

![Original equation E147](assets/equations/E147.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S406"></a>
**Original · PDF p.53:** M1 + 2M2 + R(1,1) + R(2,2) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + R(1,1) + R(2,2) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3

<a id="E148"></a>
**Equation E148 · PDF p.53 · low confidence**

**Original source text:** (3.66)

![Original equation E148](assets/equations/E148.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S407"></a>
**Original · PDF p.53:** M1 + 2M2 + R(1,1) + R(2,3) + 2R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + R(1,1) + R(2,3) + 2R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3

<a id="E149"></a>
**Equation E149 · PDF p.53 · low confidence**

**Original source text:** (3.67)

![Original equation E149](assets/equations/E149.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S408"></a>
**Original · PDF p.53:** M1 + 2M2 + R(1,2) + R(1,3) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + R(1,2) + R(1,3) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3

<a id="E150"></a>
**Equation E150 · PDF p.53 · low confidence**

**Original source text:** (3.68)

![Original equation E150](assets/equations/E150.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S409"></a>
**Original · PDF p.53:** M1 + 2M2 + R(1,3) + R(2,2) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + R(1,3) + R(2,2) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3

<a id="E151"></a>
**Equation E151 · PDF p.53 · low confidence**

**Original source text:** (3.69)

![Original equation E151](assets/equations/E151.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S410"></a>
**Original · PDF p.53:** M1 + 2M2 + R(1,3) + R(2,3) + 2R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + R(1,3) + R(2,3) + 2R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3

<a id="E152"></a>
**Equation E152 · PDF p.53 · low confidence**

**Original source text:** (3.70)

![Original equation E152](assets/equations/E152.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E153"></a>
**Equation E153 · PDF p.53 · low confidence**

**Original source text:** 2M1 + 2M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,2) ≥4F1 + 3F2 + 2F3 (3.71)

![Original equation E153](assets/equations/E153.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E154"></a>
**Equation E154 · PDF p.53 · low confidence**

**Original source text:** 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(2,1) + R(2,3) + R(3,1) ≥4F1 + 3F2 + 2F3 (3.72)

![Original equation E154](assets/equations/E154.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E155"></a>
**Equation E155 · PDF p.53 · low confidence**

**Original source text:** 2M1 + 2M2 + 2R(1,1) + 2R(2,1) + R(2,3) + R(3,2) ≥4F1 + 3F2 + 2F3 (3.73)

![Original equation E155](assets/equations/E155.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E156"></a>
**Equation E156 · PDF p.53 · low confidence**

**Original source text:** 2M1 + 2M2 + 2R(1,1) + 2R(2,1) + R(3,1) + R(3,2) ≥4F1 + 3F2 + 2F3 (3.74)

![Original equation E156](assets/equations/E156.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-54"></a>
## PDF page 54

<a id="E157"></a>
**Equation E157 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,2) + R(2,3) + R(3,1) ≥4F1 + 3F2 + 2F3 (3.75)

![Original equation E157](assets/equations/E157.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E158"></a>
**Equation E158 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,2) + R(3,1) + R(3,2) ≥4F1 + 3F2 + 2F3 (3.76)

![Original equation E158](assets/equations/E158.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E159"></a>
**Equation E159 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 2M2 + 2R(1,2) + 2R(2,1) + R(2,3) + R(3,2) ≥4F1 + 3F2 + 2F3 (3.77)

![Original equation E159](assets/equations/E159.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E160"></a>
**Equation E160 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 3M2 + R(1,1) + R(1,2) + 2R(2,2) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3 (3.78)

![Original equation E160](assets/equations/E160.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E161"></a>
**Equation E161 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 3M2 + R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3 (3.79)

![Original equation E161](assets/equations/E161.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E162"></a>
**Equation E162 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 3M2 + R(1,1) + R(1,3) + R(2,1) + 2R(2,2) + R(3,1) + R(3,2) ≥4F1 + 4F2 + 3F3 (3.80)

![Original equation E162](assets/equations/E162.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E163"></a>
**Equation E163 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 3M2 + R(1,1) + R(2,1) + 2R(2,2) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3 (3.81)

![Original equation E163](assets/equations/E163.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E164"></a>
**Equation E164 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3 (3.82)

![Original equation E164](assets/equations/E164.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E165"></a>
**Equation E165 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 3M2 + 2R(1,1) + 2R(2,1) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 2F3 (3.83)

![Original equation E165](assets/equations/E165.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E166"></a>
**Equation E166 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 3M2 + 3R(1,1) + R(1,2) + R(1,3) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3 (3.84)

![Original equation E166](assets/equations/E166.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E167"></a>
**Equation E167 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 3M2 + 3R(1,1) + R(1,3) + R(2,1) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3 (3.85)

![Original equation E167](assets/equations/E167.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E168"></a>
**Equation E168 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 3M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3 (3.86)

![Original equation E168](assets/equations/E168.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E169"></a>
**Equation E169 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 3M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3 (3.87)

![Original equation E169](assets/equations/E169.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E170"></a>
**Equation E170 · PDF p.54 · low confidence**

**Original source text:** 2M1 + 3M2 + 2R(1,1) + R(2,1) + R(2,2) + R(2,3) + 2R(3,1) ≥5F1 + 3F2 + 3F3 (3.88)

![Original equation E170](assets/equations/E170.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E171"></a>
**Equation E171 · PDF p.54 · low confidence**

**Original source text:** 3M1 + 3M2 + 3R(1,1) + 2R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥6F1 + 4F2 + 3F3 (3.89)

![Original equation E171](assets/equations/E171.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E172"></a>
**Equation E172 · PDF p.54 · low confidence**

**Original source text:** 3M1 + 4M2 + 3R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + 2R(3,2) ≥6F1 + 5F2 + 4F3 (3.90)

![Original equation E172](assets/equations/E172.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-55"></a>
## PDF page 55

<a id="H087"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="E173"></a>
**Equation E173 · PDF p.55 · low confidence**

**Original source text:** 3M1 + 4M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + R(3,1) + 2R(3,2) ≥6F1 + 5F2 + 4F3 (3.91)

![Original equation E173](assets/equations/E173.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E174"></a>
**Equation E174 · PDF p.55 · low confidence**

**Original source text:** 3M1 + 4M2 + 2R(1,2) + R(1,3) + 3R(2,1) + R(2,3) + 2R(3,2) ≥6F1 + 5F2 + 4F3 (3.92)

![Original equation E174](assets/equations/E174.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E175"></a>
**Equation E175 · PDF p.55 · low confidence**

**Original source text:** 3M1 + 4M2 + 3R(1,1) + 2R(2,1) + R(2,3) + 2R(3,1) + R(3,2) ≥7F1 + 4F2 + 4F3 (3.93)

![Original equation E175](assets/equations/E175.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S411"></a>
**Original · PDF p.55:** 这些不等式的证明步骤类似，都是从某些缓存内容和传输信号熵的和开始，然后反复使 用熵函数的子模性质:
**English:** These different types of different steps of proof are similar to similar steps of proof of these different types of different types, all beginning with the sum and beginning of certain cache content and the transmission of signal endenon and transmitting signal americon, and then repeatedly repeated and repeated after: Sub-modo-ming properties with a enstryl function: Sub-modo-moder properties with a enstrylon function sub-ming properties with astron function: Sub-modium properties with a astron function:

<a id="S412"></a>
**Original · PDF p.55:** H(A) + H(B) ≥H(A ∩B) + H(A ∪B)
**English:** H(A) + H(B) ≥H(A ∩B) + H(A ∪B)

<a id="S413"></a>
**Original · PDF p.55:** 以及解码约束(3.7)，最终得到仅包含文件熵的和，详细证明请见附录第3.A节。
**English:** For further details, please see section 3.A in appendix 3.A to the appendix to appendix 3.A. See section 3.A. See section 3.A.

<a id="S414"></a>
**Original · PDF p.55:** 注记3.3.1 (不等式组的紧致性). 本节所列86 条去对称化不等式，在经第3.3.2 小节所述 文件索引对称性与用户索引对称性扩展后（扩展所得完整不等式组见附录A），构成刻 画Cconv 14 这一14 维多面锥体的最小紧致面集合，即每一条不等式都对应该锥体的一个真 面，移除其中任意一条都会使所描述的锥体严格扩大。这一紧致性结论由下述贯穿本章 的证明链路闭合给出：
**English:** Note 3.3.1 (tightness of the non-different groups) Note 3.3.1 (tightness of the different groups) ... The 86 de-symsymsysymsysymmmization variations listed in this section 86 de-symsymsymsing variations, which constitute the minimum tight surface mass of the 14-dimensional multi-faced multi-methys of Cconv 14 on the minimum tight surface of this 14-dimensional multi-dimensional poly-mythys of Cconv 14 following an extension of the symsymmsymsymsymsogability of the index symyms of the document index indexes and the user indexes as described in subsection 3.3.2, subsection 3.3.2, as described in subsection 3.3.2 subsection (see appendix A for full variations of the expanded results to the expanded indexes to the user index) after the expansion of the sys of the document index and the user index sys as sys of the ditherm cones, note 3.3 polym polyms, which each of each variations

<a id="H088"></a>
### 1. 第3.3.1 小节及附录3.A 基于香农型不等式与编码缓存问题的固有约束，证明上述
**English:** 1. 第3.3.1 小节及附录3.A 基于香农型不等式与编码缓存问题的固有约束，Proof上述

<a id="S415"></a>
**Original · PDF p.55:** 86 条不等式均为C14 的有效外边界；结合第3.3.2 小节介绍的文件索引对称性与用 户索引对称性，附录A 由这86 条不等式扩展得到刻画Cconv
**English:** 86 variations are valid external boundaries of C14; the index indexes to documents presented in subsection 3.3.2, subsection 3.3.2, are symmetymsymmetsymmetsymmetsymmetsymmetsymmetsymmetsymmetsymmetsymmet with household indexes, appendix A, with the 86 variations expanded by these 86 variations, and the encconvvv enccconv Cconv caps. Cconv en the capc Cconv capc. A appendix A from these 86 variations of variation extensions, which were carcconvv comm C.C with the indexoconcconcv en the effective external borders of C14; the index indexes are valid external boundaries of C14, with the valid external boundaries of C14, with the indexes of C14; the indexes and the household indexes syms sysysysysysysysy the index indexes, with the 86 indexes, with the 86 variance variations 86 variations variationss with the 86 variations of 86 C 86

<a id="H089"></a>
### 14 的完整不等式组，即
**English:** a complete variant group of 14 for full variant groups, i.e. full variant groups, i.e. full variant groups of 14 for 14 of 14

<a id="S416"></a>
**Original · PDF p.55:** 其H-表示，由此确立C14 ⊆Cconv
**English:** H-s-s-s-s-in-H, which establishes C14 ⁇ Cconcconcconkovv.C14, which establishes C14 ⁇ C14 ⁇ Cconconconconvv.C14, which is the H-s-s-s-s-s-s-s-s-s-s-s-s-s/s-s-s/s-s-s-s-s/, thus establishing C14 ⁇ C14 ⁇ Cconconcconcconvv.

<a id="H090"></a>
### 14 。
**English:** 14 。

<a id="H091"></a>
### 2. 下一节将该H-表示输入cddlib 的面点转换算法，求解得到Cconv 14 的V-表示，即由
**English:** 2. 下一节将该H-表示输入cddlib 的H-to-V conversion algorithm，求解得到Cconv 14 的V-表示，即由

<a id="H092"></a>
### 60 条生成元构成的极射线集合。
**English:** 60 条Generators构成的极射线集合。

<a id="H093"></a>
### 3. 同一节对上述60 条生成元逐一显式构造满足所有放置与传输约束的编码缓存方
**English:** 3. 同一节对上述60 条Generators逐一显式构造满足所有放置与传输约束的编码缓存方

<a id="S417"></a>
**Original · PDF p.55:** 案，表明每一条生成元均对应一个实际可达的编码缓存系统，由此得到Cconv
**English:** Cconvv was obtained from Cconv, which showed that each of the generation elements of each generation element corresponds to a physically accessible encoded, encoded, cache system that actually corresponds to a physically accessible, encoded, cache system, which resulted in Cconvv being obtained from Cconv, which was obtained by Cconv., showing that each of the generation elements corresponds to a physically accessible, code-based, encoded, cache system that each of the generation element corresponds to a physically accessible, encconvv, and that as a result, the Cconvcconv was obtained from Cconv. Cconv., which was obtained, in the case, that each of the generation elements of each of the generation element corresponds to a physically accessible, code-c cache system that was actually available.

<a id="H094"></a>
### 14 ⊆C14。
**English:** 14 ⊆C14。

<a id="H095"></a>
### 4. 结合第1、3 两点可得C14 = Cconv 14 。此时，Cconv 14 的每一个真面上均存在C14 中的可达
**English:** 4. C14 = Cconv 14 is available in combination with points 1 and 3 in C14 = Cconv 14 in combination with points 1 and 3. At this time, every real face of Cconv 14 has a reachable in C14 on every face of C14 in C14. At this point, Cconv 14 has a reachable in C14 on every face of C14 in C14. At this point, Cconv 14 has a real face in C14 that is present on every real face of C14.

<a id="S418"></a>
**Original · PDF p.55:** 点使对应不等式取等号成立，依据多面锥体理论中H-表示与V-表示的对偶关系， 这等价于上述不等式组中不含任何冗余不等式，即每一条均为Cconv
**English:** Point establishes the equivalent difference equation equality of the corresponding difference equation, based on the pymmation of the PMC theory H-express-in-V-in-V-in-V-in-V-in-V-in-thesis of multi-face conceal cones theory, which is the equivalent of the difference of value not containing any red rede equivalents in the above-mentioned variable groups, i.e., each of the articles is Cconkovv-Cconv, i.e. each of the articles is Cconvv-conv, i. each of the articles is Cconvvv.

<a id="H096"></a>
### 14 的紧致面。
**English:** 14 14th TST-St the Tight Face.

<a id="S419"></a>
**Original · PDF p.55:** 因此，本节列举的86 条不等式及其在附录A 中的对称扩展，构成描述该锥体所必需且 互不冗余的最小紧致不等式集合。
**English:** Thus, the 86 variations and their symmetal extension in appendix A of the 86 variations enumerated in this section and their symmetal extension in appendix A, thus, constitute the minimum tight minimum, non-redured and non-redured, he or sheer minimum, he or she-redured, and a he or she-redured, he or she-dest, he or she-decombine, which is necessary to describe the conic cone and the minimum compact, he or each other-free, he or each other-free.


<a id="pdf-page-56"></a>
## PDF page 56

<a id="H097"></a>
### 3.3.2 编码缓存问题的对称性及其应用
**English:** 3.3.33.2 Sysysyms and their applications and applications for encode cache problem sysyms and their applications for encode cache problem encode cache issue and its application

<a id="S420"></a>
**Original · PDF p.56:** 本节讨论编码缓存问题中固有的对称性，对称性分为用户索引对称性和文件索引对 称性。利用这些对称性可以减少证明Cconv
**English:** This section discusses the symmymmy inherent in the encoded caching problem of encoding. This section discusses symmetry inherent in the encom cache problem, which is divided into user index syms for user index indexes, and document index syms for document and document index for document.

<a id="H098"></a>
### 14 所需的不等式数量。
**English:** 14 The required number of variations in the required number of variations.

<a id="S421"></a>
**Original · PDF p.56:** 用户索引对称性源于这样一个事实：从系统结构的角度来看，用户是不可区分的 ——对用户索引进行置换不会影响问题的基本约束。形式上，设¯p(·) 为用户索引集合上 的置换函数，其逆函数记为¯p−1(·)。 对于用户向服务器发送的请求向量d = (d1, d2, . . . , dK)，其置换版本定义为：
**English:** User index symmetry stems from the fact that, from the point of view of system structure, users are indisdisdisdisdisdisdis distinguishable from the point of view of the system structure: the basic constraints that the replacement of user indexes does not affect the problem are fundamental constraints that the user's indexes are not indis distinguishable - the basic constraints on the problem are not indis distinguishable - from the user's indexing. Formally, the replacement function is set at ` yip(. ) as the replacement function on the user index pool of user indexes, which is reverse function ` yip−1 (. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . the request vector d_ . . dK the user sends to the server, the request vector d the request vector d1 to the server, is the replacement version defined

<a id="E176"></a>
**Equation E176 · PDF p.56 · low confidence**

**Original source text:** d¯p = (d¯p(1), d¯p(2), . . . , d¯p(K)) (3.94)

![Original equation E176](assets/equations/E176.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E177"></a>
**Equation E177 · PDF p.56 · low confidence**

**Original source text:** d¯p−1 = (d¯p−1(1), d¯p−1(2), . . . , d¯p−1(K)) (3.95)

![Original equation E177](assets/equations/E177.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S422"></a>
**Original · PDF p.56:** 基于上述置换，可从原始放置函数ϕk 和传输编码函数ψd 出发，定义相应的置换后编码 函数：
**English:** Based on the above replacements above, the corresponding replacement-after-over-over-the-over-the-over-the-over-the-over-the-over-the-over-the-over-the-over-the-over-the-over-the-the-over-the-over-the-over-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-overs are defined from the original place-in-the-place function ⁇ k ⁇ k and the transfer-to-the-coding function ⁇ k & the transport code coding function ⁇ d ⁇ the corresponding replacement-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the-the

<a id="S423"></a>
**Original · PDF p.56:** ¯Z ≜ϕ¯p
**English:** ¯Z ≜ϕ¯p

<a id="E178"></a>
**Equation E178 · PDF p.56 · low confidence**

**Original source text:** k(W[1:N]) ≜ϕ¯p(k)(W[1:N]) = Z¯p(k) (3.96)

![Original equation E178](assets/equations/E178.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S424"></a>
**Original · PDF p.56:** ¯Xd ≜ψ¯p
**English:** ¯Xd ≜ψ¯p

<a id="E179"></a>
**Equation E179 · PDF p.56 · low confidence**

**Original source text:** d(W[1:N]) ≜ψd¯p−1([1:K])(W[1:N]) = Xd¯p−1([1:K]) (3.97)

![Original equation E179](assets/equations/E179.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S425"></a>
**Original · PDF p.56:** 在置换前后，对于任何可能的用户请求组合，用户都能使用解码函数重构所请求的文 件。对于K = 2 的系统，用户索引置换只有两种可能：恒等置换和交换两个用户。
**English:** Before and after replacement, the user can re-reconstrut the requested document by the decoding function to re-re-reset the requested document using the decoding function for any possible user requesting a combination of requests for a combination before and after the replacement. For K = 2 systems, there are only two possibilities for user indexing replacements for the user index replacement of the K = 2 system: the constant equivalent replacement and the exchange of two users. For the system K = 2, there are only two possibilities: the constant replacement and the exchange of two users.

<a id="S426"></a>
**Original · PDF p.56:** 例3.3.1. 考虑不等式M1 + R(1,2) ≥F1。应用用户索引对称性，交换M1 和M2，同时交 换用户1 和用户2 请求的文件，但最终可解码的文件保持不变，得到派生不等式：
**English:** Example 3.3.1. Consider the variable M1 + R (1, 2) ⁇ F1 ⁇ F1 ⁇ F1 as an variable M1 + R (1,2) ⁇ F1. Apply user index symsymsymsymsymsymmsymymy, exchange M1 and M2 and exchange the files requested by user1 and user 2, but the final decoded files remain unchanged and the decoded files are given the derived differences: the source-based differences are obtained by the source-based differences: the final decoded files remain unchanged and the decoded files are given the derived differences: the derived differences: the derived differences are derived from the user index symmsymsyms, exchange M1 and M2 and exchange the user1 and exchange the files requested by user1 and user2 while exchanging the user1 and the user 2 request files requested while the de code 2 files are exchanged the user2 requested by the user2 files, the de decode the de decoded de decodes will the de

<a id="E180"></a>
**Equation E180 · PDF p.56 · low confidence**

**Original source text:** M2 + R(2,1) ≥F1 (3.98)

![Original equation E180](assets/equations/E180.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S427"></a>
**Original · PDF p.56:** 文件索引对称性源于文件在系统中的对称的特性——置换文件索引不会改变问题 的本质。设ˆp(·) 为文件索引集合上的置换函数，其逆函数记为ˆp−1(·)。 对于文件请求向量d，对应的置换后请求为：
**English:** The symmetrical index of the file index is derived from the symmetric properties of the file in the system - the replacement of file indexes does not change the nature of the problem. Set ⁇ p(. ) as the replacement function on the file index collection of files to be a replacement function on the file index pool of files, the inverse function of which is ⁇ p−1(. ) is ⁇ p(.) and the inverse function is ⁇ p−1(. ). For file request vector d, the corresponding replacement request is requested for the file request vector d, the corresponding replacement request is: for file request vector d, the corresponding replacement request is: the replacement request for the request vector d, the corresponding replacement request is: the replacement request for the request vector d of the file request vector d, the corresponding replacement request is: ⁇ the change request for the request vector d of the file request vector d, the corresponding replacement request is: the corresponding replacement request for the change request after the request for the request vector d of the file. The request vector of the file request vector d. The corresponding change vector d. The request to the request vectord the

<a id="E181"></a>
**Equation E181 · PDF p.56 · low confidence**

**Original source text:** ˆp(d) = (ˆp(d1), ˆp(d2), . . . , ˆp(dK)) (3.99)

![Original equation E181](assets/equations/E181.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S428"></a>
**Original · PDF p.56:** 基于上述置换映射，可推导出新的放置函数ϕˆp
**English:** Based on the above-mentioned replacement map view based on the above based replacement map above, it can be de extradiable to export a new place-in a new place-sa new place function ⁇ ⁇ ppp ⁇ ⁇ ___s_s_s the place-sing function ⁇ _s_s_s________ ⁇ uppppp, new place-ins-position function ⁇ ⁇ p ⁇ pppp of to de dei a new place-s_s___ ⁇ __ ⁇ up ⁇ up ⁇ __ ⁇ ppp, based on the above changes above based on the above replacement maping changes instead map above based on the above. for replacement map viewing the replacement map view to the new instead to extra instead to export a new instead to export new extra instead

<a id="S429"></a>
**Original · PDF p.56:** d：
**English:** d：

<a id="S430"></a>
**Original · PDF p.56:** k 和传输编码函数ψˆp
**English:** k and the transmission code function for the transport code function and the transmission code function ⁇ ppp k and transmission code function ⁇ ppp k and transmission code function ⁇ ppppppppppppppppppppppppppppppppp k and transmission transfer code function ⁇ pppppppppppppppppppppppppppppppppppp k and transfer and transmission code of the transmission code function for the transport and transmission code function for the transmission code function ⁇ pppppppppppppppppppppppp

<a id="S431"></a>
**Original · PDF p.56:** ˆZ ≜ϕˆp
**English:** ˆZ ≜ϕˆp

<a id="E182"></a>
**Equation E182 · PDF p.56 · low confidence**

**Original source text:** k(W[1:N]) ≜ϕk(Wˆp−1(1), Wˆp−1(2), . . . , Wˆp−1(N)) = ϕk(W[1:N]) = Zk (3.100)

![Original equation E182](assets/equations/E182.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S432"></a>
**Original · PDF p.56:** ˆXd ≜ψˆp
**English:** ˆXd ≜ψˆp

<a id="E183"></a>
**Equation E183 · PDF p.56 · low confidence**

**Original source text:** d(W[1:N]) ≜ψˆp(d)(Wˆp−1(1), Wˆp−1(2), . . . , Wˆp−1(N)) = ψˆp(d)(W[1:N]) = Xˆp(d) (3.101)

![Original equation E183](assets/equations/E183.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S433"></a>
**Original · PDF p.56:** 在这种置换操作下，用户仍然能够重构所请求的文件。对于N = 3 的系统，文件索引置 换共有A3
**English:** Under this replacement operation, the user can still re-construc the requested file to re-reconcup the requested file. For N=3 systems, file index indexing for file indexing for replacement for a total A3 = A3 = 3 A3 = 3 A3 = A3 = 3 systems. For N = 3 systems, file indexing for system N = 3 for system A3 = 3 has a total A3 = A3 = A3 = 3 A3 = 3 A3 = 3 A3 = 3 A3 s for system for replacements for the system.

<a id="S434"></a>
**Original · PDF p.56:** 3 = 6 种可能。
**English:** 3 = 6 possibilities. 3 = 6 possible.

<a id="S435"></a>
**Original · PDF p.56:** 例3.3.2. 考虑不等式M1 + R(1,2) ≥F1。应用文件索引1 和文件索引2 之间的对称性（即 将原始用户请求中的文件1 替换为文件2，文件2 替换为文件1），可推导出：
**English:** Example 3.3.2. Consider the variable M1 + R + R (1, 2) ⁇ F1 ⁇ F1 ⁇ F1 ⁇ F1 . Apply symmmsymmsymisms between the File Index 1 of the file index 1 and the File Index 2 of the file. Apply symmmmsymmism between the File Index 1 of the file index 1 and the File Index 2 (i.e. replace file 1 from the original user request with file 2 and file 2 with file 1), the output can be derived from the following:

<a id="E184"></a>
**Equation E184 · PDF p.56 · low confidence**

**Original source text:** M1 + R(2,1) ≥F2 (3.102)

![Original equation E184](assets/equations/E184.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-57"></a>
## PDF page 57

<a id="H099"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S436"></a>
**Original · PDF p.57:** 类似地，应用文件索引1 和文件索引3 之间的对称性，可得：
**English:** Similarly, applying sym either index 1 to document index 1 to similarly, if available and if available: Available: Available:

<a id="E185"></a>
**Equation E185 · PDF p.57 · low confidence**

**Original source text:** M1 + R(3,2) ≥F3 (3.103)

![Original equation E185](assets/equations/E185.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S437"></a>
**Original · PDF p.57:** 下面以上一节所给最后一个不等式为例，展示如何利用文件索引对称性和用户索引 对称性从一个不等式推导出所有对应的不等式。考察第86 个不等式：
**English:** The last example of the last variant is given in the following section above, which shows the use of the index indexes of documents and user indexes to show how symmmymmsymymymyms of document indexes and user index indexes of user indexes to show how symsymsymmetry can be used to extra extras of all the corresponding variations from one variable to one. Examination of 86th variation in the 86th variation.

<a id="E186"></a>
**Equation E186 · PDF p.57 · low confidence**

**Original source text:** 3M1 + 4M2 + 3R(1,1) + 2R(2,1) + R(2,3) + 2R(3,1) + R(3,2) ≥7F1 + 4F2 + 4F3 (3.104)

![Original equation E186](assets/equations/E186.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S438"></a>
**Original · PDF p.57:** 首先，仅应用用户索引对称性（交换两个用户），可得：
**English:** First, only the user index symmetability (exchange of two users to two users) should be applied only to first, and available: first, only the user index symmetability (exchange of two users to two users), available and available: available: available: available:

<a id="E187"></a>
**Equation E187 · PDF p.57 · low confidence**

**Original source text:** 4M1 + 3M2 + 3R(1,1) + 2R(1,2) + 2R(1,3) + R(2,3) + R(3,2) ≥7F1 + 4F2 + 4F3 (3.105)

![Original equation E187](assets/equations/E187.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S439"></a>
**Original · PDF p.57:** 然后，对上述两个不等式应用文件索引1 与文件索引2 之间的对称性（将文件索引 1 与文件索引2 互换，右侧对应文件亦相应交换），可得：
**English:** Then, symism between the above two different application of the symmism between the file index 1 of the file index 1 and the file index 2 of the file index 2 (exchange of the file index 1 with the document index 2 and the corresponding right-hand counterpart files with the file index 2 file 2 and the right side with the file index 2), available and available: available:

<a id="E188"></a>
**Equation E188 · PDF p.57 · low confidence**

**Original source text:** 3M1 + 4M2 + 2R(1,2) + R(1,3) + 3R(2,2) + R(3,1) + 2R(3,2) ≥4F1 + 7F2 + 4F3 (3.106)

![Original equation E188](assets/equations/E188.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E189"></a>
**Equation E189 · PDF p.57 · low confidence**

**Original source text:** 4M1 + 3M2 + R(1,3) + 2R(2,1) + 3R(2,2) + 2R(2,3) + R(3,1) ≥4F1 + 7F2 + 4F3 (3.107)

![Original equation E189](assets/equations/E189.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S440"></a>
**Original · PDF p.57:** 若对前两个不等式应用文件索引1 与文件索引3 之间的对称性，则可得：
**English:** If the symmistic symmms application of the symmms between the first two different variants of the first two different differentes to the sym symmms between index 1 to document index 1 to the first two different variations in the first two differenter variants and index 3 to document index 3 to the file index 3 to the symm sym symmmms: it is possible to: obtain: it is obtained if the sym sy index 1 to index to document index 1 to document index 3 to document 3 to index 3 to

<a id="E190"></a>
**Equation E190 · PDF p.57 · low confidence**

**Original source text:** 3M1 + 4M2 + R(1,2) + 2R(1,3) + R(2,1) + 2R(2,3) + 3R(3,3) ≥4F1 + 4F2 + 7F3 (3.108)

![Original equation E190](assets/equations/E190.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E191"></a>
**Equation E191 · PDF p.57 · low confidence**

**Original source text:** 4M1 + 3M2 + R(1,2) + R(2,1) + 2R(3,1) + 2R(3,2) + 3R(3,3) ≥4F1 + 4F2 + 7F3 (3.109)

![Original equation E191](assets/equations/E191.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S441"></a>
**Original · PDF p.57:** 因此，基于文件索引对称性和用户索引对称性，只需证明不等式(3.104) 成立，即 可验证所有六个不等式的有效性。进而，在证明上一节所列86 个不等式后，通过对称 性扩展即可得到完整的紧致不等式组。
**English:** Therefore, based on symmsymmsymmex of the index to the document and user index symmsymsymimetry, it is sufficient to prove that the different was installed, which is valid for all six different variants. Once the 86 variants listed in the previous section of the certificate are 86 different variants are listed in the previous section, the full tight-to-different-different-different-different-different-to groups are obtained by symyx expansion. The full tight-to-different-different-different-different-to-different-different-groups is obtained by sysymy extensions.

<a id="H100"></a>
### 3.4 用于描述三文件两用户模型的多面锥体的生成元
**English:** 3.4 用于描述three files and two users模型的多面锥体的Generators

<a id="S442"></a>
**Original · PDF p.57:** 在上一节中，列举并证明了描述Cconv 14 这个14 维多面体锥的面的不等式。通过多面 体的面点转换算法（使用cddlib），可以得到Cconv 14 的V-表示，该表示由总共60 条生成 元给出。下面首先列出所有生成元。然而，在构造相应的可达方案时，由于文件索引对 称性和用户索引对称性的存在，仅需完成其中12 条生成元的构造，其余均可通过对称 性推导得出。
**English:** In the previous section, the variations in the face that describe the Cconv 14 and 14-dimensional multi-mul multiple face con cones were listed and proved. By the face conversion algorithm (using cddlib) of Cconv 14, V-al means that the V-means of Cconv 14 can be obtained from the Cconv 14 by means of the face-point conversion algorithm (using cdddlib) of the polyc face conversion algorithms of the polycmethals (using cdddlib), V-means that the expression is given by a total of 60 articles generated by the total 60 units. The following lists all the generation elements first below. However, at the time of construction of the corresponding reachable formulas, only 12 of the resulting elements had to be completed, all the rest of which could be derived by symmetal extra extrapolation.

<a id="C004"></a>
**Source caption · PDF p.57:** 表3.1 生成元
**English caption:** Table 3.1 Generators

**Table asset T001 · 表3.1**

![表3.1 original crop](assets/tables/table-3-1-p57.png)

![表3.1 original crop](assets/tables/table-3-1-p58.png)

![表3.1 original crop](assets/tables/table-3-1-p59.png)

**Extracted table rows (source / English draft):**

- PDF p.57 · **Original:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3)
  **English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3)
- PDF p.57 · **Original:** 1 0 0 1 0 0 0 0 1 0 0 1 1 1 1
  **English:** 1 0 1
- PDF p.57 · **Original:** 2 0 0 1 1 0 0 0 1 0 0 1 0 0 1
  **English:** 2 0 1
- PDF p.57 · **Original:** 3 0 0 1 0 1 0 0 0 0 0 0 1 1 1
  **English:** 3 0 1
- PDF p.57 · **Original:** 4 0 0 1 1 1 0 0 0 0 0 0 0 0 0
  **English:** 4 0 1 0
- PDF p.58 · **Original:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3)
  **English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3)
- PDF p.58 · **Original:** 5 0 1 0 0 0 0 1 0 1 1 1 0 1 0
  **English:** 5 0 1 0
- PDF p.58 · **Original:** 6 0 1 0 1 0 0 1 0 0 1 0 0 1 0
  **English:** 6 0 1 0
- PDF p.58 · **Original:** 7 0 1 0 0 1 0 0 0 1 1 1 0 0 0
  **English:** 7 0 1 0
- PDF p.58 · **Original:** 8 0 1 0 1 1 0 0 0 0 0 0 0 0 0
  **English:** 8 0 1 0
- PDF p.58 · **Original:** 9 1 0 0 0 0 1 1 1 1 0 0 1 0 0
  **English:** 9 1 0
- PDF p.58 · **Original:** 10 1 0 0 1 1 0 0 0 0 0 0 0 0 0
  **English:** 10 1 0
- PDF p.58 · **Original:** 11 1 0 0 0 1 1 1 0 0 0 0 0 0 0
  **English:** 11 1 0
- PDF p.58 · **Original:** 12 1 0 0 1 0 0 0 1 0 0 1 0 0 0
  **English:** 12 1 0
- PDF p.58 · **Original:** 13 1 1 0 1 0 1 1 1 1 1 1 1 1 0
  **English:** 13 1 0
- PDF p.58 · **Original:** 14 1 1 0 0 1 1 1 1 1 1 1 1 1 0
  **English:** 14 1 0
- PDF p.58 · **Original:** 15 1 1 0 1 1 1 1 0 1 0 0 1 0 0
  **English:** 15 1 0
- PDF p.58 · **Original:** 16 1 1 0 1 1 0 0 1 1 1 1 0 0 0
  **English:** 16 1 0
- PDF p.58 · **Original:** 17 1 0 1 1 0 1 1 1 1 0 1 1 1 1
  **English:** 17 1 0 1
- PDF p.58 · **Original:** 18 1 0 1 0 1 1 1 1 1 0 1 1 1 1
  **English:** 18 1 0 1
- PDF p.58 · **Original:** 19 1 0 1 1 1 1 1 0 0 0 1 0 0 1
  **English:** 19 1 0 1
- PDF p.58 · **Original:** 20 1 0 1 1 1 0 0 1 0 0 1 1 1 1
  **English:** 20 1 0 1
- PDF p.58 · **Original:** 21 0 1 1 1 0 1 1 1 1 1 1 1 1 1
  **English:** 21 0 1
- PDF p.58 · **Original:** 22 0 1 1 0 1 1 1 1 1 1 1 1 1 1
  **English:** 22 0 1
- PDF p.58 · **Original:** 23 0 1 1 1 1 1 0 0 1 0 1 1 1 1
  **English:** 23 0 1
- PDF p.58 · **Original:** 24 0 1 1 1 1 0 1 1 1 1 0 0 1 1
  **English:** 24 0 1
- PDF p.58 · **Original:** 25 1 1 1 1 2 1 1 1 1 1 1 0 0 1
  **English:** 25 1 2 1 0 1
- PDF p.58 · **Original:** 26 1 1 1 1 2 1 1 0 1 0 1 1 1 1
  **English:** 26 1 2 1 0 1
- PDF p.58 · **Original:** 27 1 1 1 1 2 0 0 1 1 1 1 1 1 1
  **English:** 27 1 2 0 1
- PDF p.58 · **Original:** 28 1 1 1 2 1 1 0 1 1 0 1 1 1 1
  **English:** 28 1 2 1 0 1
- PDF p.58 · **Original:** 29 1 1 1 2 1 0 1 1 1 1 1 1 0 1
  **English:** 29 1 2 1 0 1
- PDF p.58 · **Original:** 30 1 1 1 2 1 1 1 0 1 1 0 1 1 1
  **English:** 30 1 2 1 0 1
- PDF p.58 · **Original:** 31 1 1 1 2 0 1 1 1 1 1 1 1 1 1
  **English:** 31 1 2 0 1
- PDF p.58 · **Original:** 32 1 1 1 0 2 1 1 1 1 1 1 1 1 1
  **English:** 32 1 0 2 1
- PDF p.58 · **Original:** 33 1 0 2 1 2 1 1 0 0 0 1 1 1 1
  **English:** 33 1 0 2 1 0 1
- PDF p.58 · **Original:** 34 1 0 2 2 1 0 1 1 0 0 1 1 1 1
  **English:** 34 1 0 2 1 0 1
- PDF p.58 · **Original:** 35 1 2 0 1 2 1 1 1 1 1 1 0 1 0
  **English:** 35 1 2 0 1 2 1 0
- PDF p.58 · **Original:** 36 1 2 0 2 1 1 0 1 1 1 1 1 1 0
  **English:** 36 1 2 0 2 1 0
- PDF p.58 · **Original:** 37 2 1 0 1 2 1 1 1 1 1 1 1 0 0
  **English:** 37 2 1 0 1 2 1 0
- PDF p.58 · **Original:** 38 2 1 0 2 1 1 1 1 1 0 1 1 1 0
  **English:** 38 2 1 0
- PDF p.58 · **Original:** 39 0 1 2 2 1 1 1 0 1 1 1 1 1 1
  **English:** 39 0 1 2 1 0 1
- PDF p.58 · **Original:** 40 0 1 2 1 2 0 1 1 1 1 1 1 1 1
  **English:** 40 0 1 2 0 1
- PDF p.58 · **Original:** 41 2 0 1 1 2 1 1 1 1 0 0 1 1 1
  **English:** 41 2 0 1 2 1 0 1
- PDF p.58 · **Original:** 42 2 0 1 2 1 1 1 1 1 0 1 1 0 1
  **English:** 42 2 0 1 2 1 0 1
- PDF p.58 · **Original:** 43 0 2 1 2 1 1 1 1 1 1 0 1 1 1
  **English:** 43 0 2 1 0 1
- PDF p.58 · **Original:** 44 0 2 1 1 2 1 0 1 1 1 1 1 1 1
  **English:** 44 0 2 1 0 1
- PDF p.58 · **Original:** 45 1 1 2 2 2 1 1 0 1 1 1 1 1 1
  **English:** 45 1 2 1 0 1
- PDF p.58 · **Original:** 46 1 1 2 2 2 0 1 1 1 1 1 1 1 1
  **English:** 46 1 2 0 1
- PDF p.58 · **Original:** 47 1 2 1 2 2 1 1 1 1 1 0 1 1 1
  **English:** 47 1 2 1 0 1
- PDF p.58 · **Original:** 48 1 2 1 2 2 1 0 1 1 1 1 1 1 1
  **English:** 48 1 2 1 0 1
- PDF p.58 · **Original:** 49 2 1 1 2 2 1 1 1 1 0 1 1 1 1
  **English:** 49 2 1 0 1
- PDF p.59 · **Original:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3)
  **English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3)
- PDF p.59 · **Original:** 50 2 1 1 2 2 1 1 1 1 1 1 1 0 1
  **English:** 50 2 1 0 1
- PDF p.59 · **Original:** 51 2 2 1 3 2 1 1 1 1 1 1 1 1 1
  **English:** 51 2 1 3 2 1
- PDF p.59 · **Original:** 52 2 2 1 2 3 1 1 1 1 1 1 1 1 1
  **English:** 52 2 1 2 3 1
- PDF p.59 · **Original:** 53 2 1 2 3 2 1 1 1 1 1 1 1 1 1
  **English:** 53 2 1 2 3 2 1
- PDF p.59 · **Original:** 54 2 1 2 2 3 1 1 1 1 1 1 1 1 1
  **English:** 54 2 1 2 3 1
- PDF p.59 · **Original:** 55 1 2 2 3 2 1 1 1 1 1 1 1 1 1
  **English:** 55 1 2 3 2 1
- PDF p.59 · **Original:** 56 1 2 2 2 3 1 1 1 1 1 1 1 1 1
  **English:** 56 1 2 3 1
- PDF p.59 · **Original:** 57 0 2 2 2 2 1 1 1 1 1 1 1 1 1
  **English:** 57 0 2 1
- PDF p.59 · **Original:** 58 2 0 2 2 2 1 1 1 1 0 1 1 1 1
  **English:** 58 2 0 2 1 0 1
- PDF p.59 · **Original:** 59 2 2 0 2 2 1 1 1 1 1 1 1 1 0
  **English:** 59 2 0 2 1 0
- PDF p.59 · **Original:** 60 2 2 2 3 3 1 1 1 1 1 1 1 1 1
  **English:** 60 2 3 1


<a id="pdf-page-58"></a>
## PDF page 58

<a id="C005"></a>
**Source caption · PDF p.58:** 表3.1 生成元（续表）
**English caption:** Table 3.1 Generators (continued)


<a id="pdf-page-59"></a>
## PDF page 59

<a id="H101"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="C006"></a>
**Source caption · PDF p.59:** 表3.1 生成元（续表）
**English caption:** Table 3.1 Generators (continued)

<a id="S443"></a>
**Original · PDF p.59:** 考虑到用户索引对称性和文件索引对称性，可以看出表3.1中的60 条极射线是下 表3.2中给出的12 条极射线经过对称扩展后的版本。
**English:** Considering the symmsymsymmsymsymmsymmsymsymmsymsysymsysymms of user indexes and document index indexes to the document indexes, it can be seen that 60 of the auroral rays in table 3.1.1 are the 12 polar ray rays given in table 3.2 below, the 12 polar rays given in table 3.2, below, in a version of 12, which has been sysep expanded by sysen. You can see that 60 polar rays in table 3.1 are the sysy-extered versions.

<a id="C007"></a>
**Source caption · PDF p.59:** 表3.2 生成元（去对称化）
**English caption:** Table 3.2 Generators (after removing symmetry)

**Table asset T002 · 表3.2**

![表3.2 original crop](assets/tables/table-3-2-p59.png)

**Extracted table rows (source / English draft):**

- PDF p.59 · **Original:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3)
  **English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3)
- PDF p.59 · **Original:** 1 0 0 1 0 0 0 0 1 0 0 1 1 1 1
  **English:** 1 0 1
- PDF p.59 · **Original:** 2 0 0 1 0 1 0 0 0 0 0 0 1 1 1
  **English:** 2 0 1
- PDF p.59 · **Original:** 3 0 0 1 1 1 0 0 0 0 0 0 0 0 0
  **English:** 3 0 1 0
- PDF p.59 · **Original:** 4 0 1 1 0 1 0 1 1 1 1 1 1 1 1
  **English:** 4 0 1
- PDF p.59 · **Original:** 5 0 1 1 1 1 0 1 0 0 1 0 1 1 1
  **English:** 5 0 1
- PDF p.59 · **Original:** 6 1 1 1 0 2 1 1 1 1 1 1 1 1 1
  **English:** 6 1 0 2 1
- PDF p.59 · **Original:** 7 1 1 1 1 2 1 1 1 1 1 1 0 0 1
  **English:** 7 1 2 1 0 1
- PDF p.59 · **Original:** 8 0 1 2 1 2 0 0 1 1 1 1 1 1 1
  **English:** 8 0 1 2 0 1
- PDF p.59 · **Original:** 9 1 1 2 2 2 1 1 1 0 1 1 1 1 1
  **English:** 9 1 2 1 0 1
- PDF p.59 · **Original:** 10 2 2 1 3 2 1 1 1 1 1 1 1 1 1
  **English:** 10 2 1 3 2 1
- PDF p.59 · **Original:** 11 2 2 0 2 2 1 1 1 1 1 1 1 1 0
  **English:** 11 2 0 2 1 0
- PDF p.59 · **Original:** 12 2 2 2 3 3 1 1 1 1 1 1 1 1 1
  **English:** 12 2 3 1

<a id="S444"></a>
**Original · PDF p.59:** 下文展示实现表3.2中12 条极射线的可达性方案，并将说明如何利用文件索引对称 性和用户索引对称性证明表3.1中的其他极射线也是可达的。
**English:** The following table below shows the programme of reaching the 12 arc rays in table 3.2, which is shown the reachability options for achieving 12 arc ray rays of the 12 arc rays in table 3.2, and will explain how the use of the document index symmsymmymmymymymymymymymyyyyyyyyyymyyyyyymyyyyyyyyyyyyyyyyy other arc-rays in table 3.1.1 are also available.

<a id="E192"></a>
**Equation E192 · PDF p.59 · low confidence**

**Original source text:** 1. 极射线1：F1 = F2 = 0, F3 = 1, M1 = M2 = 0, R(1,1) = R(1,2) = R(2,1) = R(2,2) = 0,

![Original equation E192](assets/equations/E192.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E193"></a>
**Equation E193 · PDF p.59 · low confidence**

**Original source text:** R(1,3) = R(2,3) = R(3,1) = R(3,2) = R(3,3) = 1。对应的可达方案为：Z1 = Z2 = ϕ，

![Original equation E193](assets/equations/E193.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E194"></a>
**Equation E194 · PDF p.59 · low confidence**

**Original source text:** X11 = X12 = X21 = X22 = ϕ，X13 = X23 = X31 = X32 = X33 = W3。在构造完这

![Original equation E194](assets/equations/E194.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S445"></a>
**Original · PDF p.59:** 条极射线后，观察表3.1中的第5 条极射线：
**English:** After the antho-o-ray, after the antho-po-ray, the observation table 3.1, table 3.1, table 3.1, in Table 3.1, for Article 5 ode-o-rado-radobobobobobobobobobi ray: 5 Article 5 at the once-o-o-radio ray: 5 radi ray: 5 radi ray: 5 radi rays: 5 radi rays: in the table 3.1.1 in the view table 3.1. 3.1: 5 radio-ray: 5 radio rays: 5 radio ray: 5 radio rays: 5 radio-ray: 5 radio rays: 5 radi rays: 5 radio rays: 5 radio ray: 5 radi rays after the bar polar ray after the an arc ato-o-o- ray after the an atr at the bar at the an atom ray after the an a ray after the an atr at a ray after the point in table 3.1 3.1 3.1 3.1 3.1 3.1 3.1 3.1 3.1

<a id="S446"></a>
**Original · PDF p.59:** F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 0 1 0 0 0 0 1 0 1 1 1 0 1 0
**English:** F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 0 1 0


<a id="pdf-page-60"></a>
## PDF page 60

<a id="S447"></a>
**Original · PDF p.60:** 观察前五个维度，发现该向量与已构造方案的唯一区别在于此处的F2 替换了原 向量中的F3。因此，在传输文件内容的部分，应用F2 和F3 之间的文件索引对称 性。用ˆXij 表示新向量在传输阶段需要传输的内容。根据文件索引对称性，可得： ˆX11 = X11，ˆX12 = X13，ˆX13 = X12，ˆX21 = X31，ˆX22 = X33，ˆX23 = X32，ˆX31 = X21， ˆX32 = X23，ˆX33 = X22。ˆX11 = ˆX13 = ˆX31 = ˆX33 = ϕ，ˆX12 = ˆX21 = ˆX22 = ˆX23 = ˆX32 = W3 = ˆ W2。因此，可以直接构造该向量对应的方案。类似地，利用F1 和F3 之间的对称性，可得：
**English:** The only difference between the vector and the tectonic programme found in the first five dimensions was observed that the F2 here replaced F3 in the original vector by the F2 where the F3 was replaced in the first five dimensions. Thus, in the part of the transport file content, the index of the file between F2 and F3 should be used for the application of the symmymymymyyyyyyyyyyness of the file contents of the transfer file. The new vector is expressed in ⁇ Xij as what is to be transmitted during the transfer phase. Based on the symisticalness of the document index, available: ⁇ X11 = X11, ⁇ 11 = X11, ⁇ 11 ⁇ 11, ⁇ 11 = ⁇ 11, ⁇ X31 = ⁇ X31 = ⁇ X33 ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ 13 ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ 13 ⁇ ⁇ 12 ⁇ 12, X12, ⁇ ⁇ 12 ⁇ ⁇ ⁇ ⁇

<a id="S448"></a>
**Original · PDF p.60:** F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 0 0 0 0 1 1 1 1 0 0 1 0 0
**English:** F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 0

<a id="H102"></a>
### 2. 极射线2：F1 = F2 = 0，F3 = 1，M1 = 0，M2 = 1，R(1,1) = R(1,2) = R(1,3) =
**English:** 2. 极射线2：F1 = F2 = 0，F3 = 1，M1 = 0，M2 = 1，R(1,1) = R(1,2) = R(1,3) =

<a id="E195"></a>
**Equation E195 · PDF p.60 · low confidence**

**Original source text:** R(2,1) = R(2,2) = R(2,3) = 0，R(3,1) = R(3,2) = R(3,3) = 1。对应的可达方案为：Z1 =

![Original equation E195](assets/equations/E195.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E196"></a>
**Equation E196 · PDF p.60 · low confidence**

**Original source text:** ϕ, Z2 = W3，X11 = X12 = X13 = X21 = X22 = X23 = ϕ，X31 = X32 = X33 = W3。

![Original equation E196](assets/equations/E196.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S449"></a>
**Original · PDF p.60:** 构造完成后，考察以下向量：
**English:** After the construction has been completed, the following vectors are examined: The following vectors: The following vectors are examined after the construction of the structure has been completed:

<a id="S450"></a>
**Original · PDF p.60:** F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 0 0 1 1 0 0 0 1 0 0 1 0 0 1
**English:** F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 0 1

<a id="S451"></a>
**Original · PDF p.60:** 观察发现M1 和M2 被交换了；基于用户索引对称性，可得：ˆX11 = X11，ˆX12 = X21，
**English:** M1 and M2 were exchanged and observed that M1 and M2 were exchanged; based on user index symmmymism of the indexes, available: ⁇ X11 = X11, ⁇ X12 = X11, ⁇ X12 = X21, ⁇ 11 X11, ⁇ X12 = X21, ⁇ X12 = X21, ⁇ 12 = X21, X21, ⁇ 12 = X21, ⁇ 12 = X21, X12 = X21, X12 = X21, X12 , X12, X21, X12, X12, X21, X12, observation observed that M1 and M2 had been exchanged and M1 and M2 were exchanged; based on the symmymynessnessness of the user index, available, based on the user, available: ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ 11 ⁇ 11 ⁇ 11 ⁇ 11 ⁇ X11

<a id="E197"></a>
**Equation E197 · PDF p.60 · low confidence**

**Original source text:** ˆX13 = X31，ˆX21 = X12，ˆX22 = X22，ˆX23 = X32，ˆX31 = X13，ˆX32 = X23，ˆX33 = X33。

![Original equation E197](assets/equations/E197.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E198"></a>
**Equation E198 · PDF p.60 · low confidence**

**Original source text:** Z1 = ϕ = ˆZ2, Z2 = W3 = ˆZ1，X11 = X12 = X13 = X21 = X22 = X23 = ϕ = ˆX11 =

![Original equation E198](assets/equations/E198.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E199"></a>
**Equation E199 · PDF p.60 · low confidence**

**Original source text:** ˆX21 = ˆX31 = ˆX12 = ˆX22 = ˆX32，X31 = X32 = X33 = W3 = ˆX13 = ˆX23 = ˆX33。从而

![Original equation E199](assets/equations/E199.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S452"></a>
**Original · PDF p.60:** 证明该向量也是可达的，并通过用户索引对称性找到了该向量对应的方案。然后， 分别应用F1 与F3 之间、F2 与F3 之间的文件索引对称性于这两个向量，可得：
**English:** Proves that the vector is also accessible and a solution for the vector is found by the user index symmetric symmetrics of the user index that show the vector. Then, applying the file index symmetries of the files between F1 and F3 and F2 and F3 respectively, and F2 and F3 respectively, to the same vectors, the index indexes of the files are used to the same index symmymmms in each of these vectors, respectively, using the file index symogs between F1 and F3 and F2 and F3 respectively, available: available: available: available: available: available:

<a id="S453"></a>
**Original · PDF p.60:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 0 1 0 1 0 0 1 0 0 1 0 0 1 0 2 0 1 0 0 1 0 0 0 1 1 1 0 0 0 3 1 0 0 0 1 1 1 1 0 0 0 0 0 0 4 1 0 0 1 0 1 0 0 1 0 0 1 0 0
**English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 0 2 0 1 0 3 1 0 4 1 0

<a id="E200"></a>
**Equation E200 · PDF p.60 · low confidence**

**Original source text:** 3. 极射线3：F1 = F2 = 0，F3 = 1，M1 = 1，M2 = 1，R(1,1) = R(1,2) = R(1,3) = R(2,1) =

![Original equation E200](assets/equations/E200.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E201"></a>
**Equation E201 · PDF p.60 · low confidence**

**Original source text:** R(2,2) = R(2,3) = R(3,1) = R(3,2) = R(3,3) = 0。对应的可达方案为：Z1 = Z2 = W3，

![Original equation E201](assets/equations/E201.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E202"></a>
**Equation E202 · PDF p.60 · low confidence**

**Original source text:** X11 = X12 = X13 = X21 = X22 = X23 = X31 = X32 = X33 = ϕ。利用文件索引对

![Original equation E202](assets/equations/E202.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S454"></a>
**Original · PDF p.60:** 称性，可得：
**English:** sym , available: , available: . Available: . Available: . Available: .


<a id="pdf-page-61"></a>
## PDF page 61

<a id="H103"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S455"></a>
**Original · PDF p.61:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 0 1 0 1 1 0 0 0 0 0 0 0 0 0 2 1 0 0 1 1 0 0 0 0 0 0 0 0 0
**English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 0 2 1 0

<a id="H104"></a>
### 4. 极射线4：F1 = 0，F2 = F3 = 1，M1 = 0, M2 = 1，R(1,1) = 0，R(1,2) = R(1,3) =
**English:** 4. 极射线4：F1 = 0，F2 = F3 = 1，M1 = 0, M2 = 1，R(1,1) = 0，R(1,2) = R(1,3) =

<a id="E203"></a>
**Equation E203 · PDF p.61 · low confidence**

**Original source text:** R(2,1) = R(2,2) = R(2,3) = R(3,1) = R(3,2) = R(3,3) = 1。对应的可达方案为：Z1 = ϕ，

![Original equation E203](assets/equations/E203.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E204"></a>
**Equation E204 · PDF p.61 · low confidence**

**Original source text:** Z2 = W2 ⊕W3，X11 = ϕ，X13 = X21 = X22 = X23 = W2，X12 = X31 = X32 =

![Original equation E204](assets/equations/E204.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S456"></a>
**Original · PDF p.61:** X33 = W3。利用文件索引对称性和用户索引对称性，可得：
**English:** X33 = W3 = W3.

<a id="S457"></a>
**Original · PDF p.61:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 1 1 0 1 0 1 1 1 1 1 1 1 1 0 2 1 1 0 0 1 1 1 1 1 1 1 1 1 0 3 1 0 1 1 0 1 1 1 0 1 1 1 1 1 4 1 0 1 0 1 1 1 1 0 1 1 1 1 1 5 0 1 1 1 0 0 1 1 1 1 1 1 1 1
**English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 0 2 1 0 3 1 0 1 4 1 0 1 5 0 1

<a id="E205"></a>
**Equation E205 · PDF p.61 · low confidence**

**Original source text:** 5. 极射线5：F1 = 0，F2 = F3 = 1，M1 = M2 = 1，R(1,1) = R(1,3) = R(2,1) = R(2,3) = 0，

![Original equation E205](assets/equations/E205.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E206"></a>
**Equation E206 · PDF p.61 · low confidence**

**Original source text:** R(1,2) = R(2,2) = R(3,1) = R(3,2) = R(3,3) = 1。对应的可达方案为：Z1 = W2, Z2 = W3，

![Original equation E206](assets/equations/E206.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E207"></a>
**Equation E207 · PDF p.61 · low confidence**

**Original source text:** X11 = X13 = X21 = X23 = ϕ，X12 = X22 = W2，X31 = X33 = W3，X32 = W2 ⊕W3。

![Original equation E207](assets/equations/E207.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S458"></a>
**Original · PDF p.61:** 利用文件索引对称性和用户索引对称性，可得：
**English:** Use of file index symmsymmsymmsymmsymmsymmsymms by the index to the file index and user index symsyms by the user index and user index symsymsymsymsymsymsyms by document index and user index syms by user accessible, available: Available: Available: Available: Available: Available: Available: Available: Available: Available: Available: Available: Available: Available: Available: Available: Available:

<a id="S459"></a>
**Original · PDF p.61:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 1 1 0 1 1 1 1 0 1 0 0 1 0 0 2 1 1 0 1 1 1 0 0 1 1 1 0 0 0 3 1 0 1 1 1 1 1 0 0 1 0 0 1 1 4 1 0 1 1 1 1 0 0 0 0 1 1 1 1 5 0 1 1 1 1 0 1 1 1 1 0 0 1 1
**English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 0 2 1 0 3 1 0 1 4 1 0 1 5 0 1

<a id="H105"></a>
### 6. 极射线6：F1 = F2 = F3 = 1，M1 = 0, M2 = 2，R(1,1) = R(1,2) = R(1,3) =
**English:** 6. 极射线6：F1 = F2 = F3 = 1，M1 = 0, M2 = 2，R(1,1) = R(1,2) = R(1,3) =

<a id="E208"></a>
**Equation E208 · PDF p.61 · low confidence**

**Original source text:** R(2,1) = R(2,2) = R(2,3) = R(3,1) = R(3,2) = R(3,3) = 1。对应的可达方案为：Z1 =

![Original equation E208](assets/equations/E208.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E209"></a>
**Equation E209 · PDF p.61 · low confidence**

**Original source text:** ϕ, Z2 = (W1 ⊕W2, W2 ⊕W3)，X11 = X12 = X13 = W1，X21 = X22 = X23 = W2，

![Original equation E209](assets/equations/E209.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S460"></a>
**Original · PDF p.61:** X31 = X32 = X33 = W3。利用用户索引对称性，可得：
**English:** X31 = X32 = X32 = X32 = X33 = X33 = W3 = W3. Using user index symymsymms, available and available: Available: Available: Available: Using user index symymymymymyness.

<a id="S461"></a>
**Original · PDF p.61:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 1 1 1 2 0 1 1 1 1 1 1 1 1 1
**English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 2 0 1


<a id="pdf-page-62"></a>
## PDF page 62

<a id="H106"></a>
### 7. 极射线7：F1 = F2 = F3 = 1，M1 = 1, M2 = 2，R(1,1) = R(1,2) = R(1,3) =
**English:** 7. 极射线7：F1 = F2 = F3 = 1，M1 = 1, M2 = 2，R(1,1) = R(1,2) = R(1,3) =

<a id="E210"></a>
**Equation E210 · PDF p.62 · low confidence**

**Original source text:** R(2,1) = R(2,2) = R(2,3) = R(3,3) = 1，R(3,1) = R(3,2) = 0。对应的可达方案为：

![Original equation E210](assets/equations/E210.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E211"></a>
**Equation E211 · PDF p.62 · low confidence**

**Original source text:** Z1 = W3, Z2 = (W1, W2)，X11 = X12 = W1, X13 = W1 ⊕W3, X21 = X22 =

![Original equation E211](assets/equations/E211.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S462"></a>
**Original · PDF p.62:** W2, X23 = W2 ⊕W3, X31 = X32 = ϕ, X33 = W3。利用文件索引对称性和用户索引 对称性，可得：
**English:** W2, X23 = W2, X23 = W2 ⁇ W3 ⁇ W2 ⁇ W3, X31 = X31 = X32 = X32 = ⁇ ⁇ ⁇ ⁇ , X33 = W3 , X33 = W3. Use file index symmsym sym symsyms and user indexes, available: Available: Available: Available, using file index symm sym symms and user index. Use file index syms and user index indexes. Use file index symsymsyms and user index. Use file index syms symsysymymsyyyyyyyyymsyy symsyms and user index. Available:::: Available::::::

<a id="S463"></a>
**Original · PDF p.62:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 1 1 1 1 2 1 1 1 0 1 0 1 1 1 2 1 1 1 1 2 1 0 0 1 1 1 1 1 1 3 1 1 1 2 1 1 1 0 1 0 1 1 1 1 4 1 1 1 2 1 1 0 1 1 1 1 1 0 1 5 1 1 1 2 1 1 1 0 1 1 0 1 1 1
**English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 2 1 0 1 3 1 2 1 0 1 4 1 2 1 0 1 5 1 2 1 0 1

<a id="E212"></a>
**Equation E212 · PDF p.62 · low confidence**

**Original source text:** 8. 极射线8：F1 = 0, F2 = 1, F3 = 2, M1 = 1, M2 = 2, R(1,1) = R(1,2) = 0, R(1,3) =

![Original equation E212](assets/equations/E212.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S464"></a>
**Original · PDF p.62:** R(2,1) = R(2,2) = R(2,3) = R(3,3) = 1, R(3,1) = R(3,2) = 1。对应的可达方案为：将W3 拆分为两个大小相等的部分U1 和U2，即W3 = (U1, U2)。Z1 = U2, Z2 = (W2, U1)，
**English:** R(2,1) = R(2,1) = R(2,2) = R(2,3) = R(3,3) = R(3,3) = 1, R(3, 1) = R(3,1) = R(3), 2) = 1. Cor equivalent achiable option is to split W3 into two equal and equal parts of U1 and U2 and two equal sizes of U1 and U2, that is, W3 = W3 = (U1, U2, U2, Z2 = U2, Z2 = U2 = U2 , Z2 = (W2, U1) = (W2, U1) = 1). The corresponding achiable option is to split W3 into two equal and equal parts of U1 and U2, that is W3 = W3 = (U1, U2, U2, U2, Z1 = U1), (W2, U1), (W2, U1), U1), U1), (U1), (U2), U1), U1), (U2), (U2), U1), U1), (U1), (U2), U1), (U2), U1), U1), U1), U1),

<a id="E213"></a>
**Equation E213 · PDF p.62 · low confidence**

**Original source text:** X11 = X12 = ϕ, X13 = U2，X21 = X22 = W2, X23 = (W2 ⊕U2)，X31 = X32 =

![Original equation E213](assets/equations/E213.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S465"></a>
**Original · PDF p.62:** U1, X33 = (U1 ⊕U2)。利用文件索引对称性和用户索引对称性，可得：
**English:** Using the symmsymymymymymymymymymymymymymymymymymymymymymymymymy symmsym symmmymymym symmmymyyy symmmsymyymymyyymymyness and user index symm sym symmsysymsyyyymyyyyymymyyyyyyyymyyymyyym index user index indexes, available and available: Available: available:: available: available: available: available: available: available: available: , U1, U1, X33 = = (U1, X33 = (U1 ⁇ U1 ⁇ U2). (U1 ⁇ U2 U1 ⁇ U2. (U1 ⁇ U1 ⁇ U2).

<a id="S466"></a>
**Original · PDF p.62:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 1 0 2 1 2 1 1 1 0 0 1 1 1 1 2 1 0 2 2 1 1 0 1 1 0 1 1 1 1 3 1 2 0 1 2 1 1 1 1 1 1 0 1 0 4 1 2 0 2 1 1 0 1 1 1 1 1 1 0 5 2 1 0 1 2 1 1 1 1 1 1 1 0 0 6 2 1 0 2 1 1 1 1 1 1 0 1 1 0 7 0 1 2 2 1 0 1 1 0 1 1 1 1 1 8 2 0 1 1 2 1 1 1 1 0 0 1 1 1 9 2 0 1 2 1 1 1 1 1 0 1 1 0 1 10 0 2 1 2 1 0 1 1 1 1 1 0 1 1 11 0 2 1 1 2 0 1 0 1 1 1 1 1 1
**English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 0 2 1 0 1 3 1 2 0 1 2 1 0 4 1 2 0 2 1 0 5 2 1 0 1 2 1 0 6 2 1 0 7 0 1 2 1 0 1 8 2 0 1 2 1 0 1 9 2 0 1 2 1 0 1 10 0 2 1 0 1 11 0 2 1 2 0 1

<a id="E214"></a>
**Equation E214 · PDF p.62 · low confidence**

**Original source text:** 9. 极射线9：F1 = F2 = 1, F3 = 2, M1 = M2 = 2, R(2,1) = 0, R(1,1) = R(1,2) = R(1,3) =

![Original equation E214](assets/equations/E214.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S467"></a>
**Original · PDF p.62:** R(2,2) = R(2,3) = R(3,1) = R(3,2) = R(3,3) = 1。对应的可达方案为：将W3 拆分为 两个大小相等的部分U1 和U2，即W3 = (U1, U2)。Z1 = (W2, U1), Z2 = (W1, U2)，
**English:** R(2,2) = R(2,2) = R(2,2) = R(3, 1) = R(3, 1) = R(3,2) = R(3,2) = R(3,3) = 1. Cor equivalent acable formula is: split W3 into two equal and equal parts U1 and U2 of two equal sizes U1 and equal sizes U2 and equal sizes U1 and U2 of equal sizes, i.e., W3 = (U1, U2. U2. Z1 = (W2, U1), Z2 = (W1, U2), Z2 = (W1, U2) = (W1, U2), Z2 = (W1, U2) ), Z2 = (W1 U2), U2) = (W1 U2), U2), Z2 = (W1 U2), U2), Z2 = (W1, U2)), U2), Z2 = (W1 U2), U2), U2), U2), U1), U1), Z2 = (W1 ), U2), U2), U2), U2), (W1, U2), U2), (W1, U2), U2),

<a id="E215"></a>
**Equation E215 · PDF p.62 · low confidence**

**Original source text:** X11 = W1, X12 = W1 ⊕W2, X13 = W1 ⊕U1，X21 = 0, X22 = W2, X23 = U1，

![Original equation E215](assets/equations/E215.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S468"></a>
**Original · PDF p.62:** X31 = U2, X32 = W2 ⊕U2, X33 = U1 ⊕U2。利用文件索引对称性和用户索引对称 性，可得：
**English:** X31 = U2, X32 = U2, X32 = W2 ⁇ U2, X33 = W2 ⁇ U2, X33 = U1 ⁇ U2 ⁇ U2. Available: Available: Using file index symmsymymymymique and user index sym symms for file index and user index sym symsyms for user index syms and user index sym symsyms. Available: Available: Available: Available: . Available:


<a id="pdf-page-63"></a>
## PDF page 63

<a id="H107"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S469"></a>
**Original · PDF p.63:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 1 1 2 2 2 1 0 1 1 1 1 1 1 1 2 1 2 1 2 2 1 1 1 1 1 1 0 1 1 3 1 2 1 2 2 1 0 1 1 1 1 1 1 1 4 2 1 1 2 2 1 1 1 1 1 0 1 1 1 5 2 1 1 2 2 1 1 1 1 1 1 1 0 1
**English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 2 1 0 1 3 1 2 1 0 1 4 2 1 0 1 5 2 1 0 1

<a id="E216"></a>
**Equation E216 · PDF p.63 · low confidence**

**Original source text:** 10. 极射线10：F1 = F2 = 2, F3 = 1, M1 = 3, M2 = 2, R(1,1) = R(1,2) = R(1,3) =

![Original equation E216](assets/equations/E216.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S470"></a>
**Original · PDF p.63:** R(2,1) = R(2,2) = R(2,3) = R(3,1) = R(3,2) = R(3,3) = 1。对应的可达方案为：将W1 拆分为两个大小相等的部分U1 和U2，即W1 = (U1, U2)。将W2 拆分为两个大小
**English:** R(2,1) = R(2,1) = R(2,2) = R(2,3) = R(3,3) = R(3, 1) = R(3,2) = R(3,2) = R(3) = R(3,3) = 1. Cor equivalent achiable option is to split W1 into two equal and equal parts of U1 and U2, or W1 = (U1, U2). The corresponding achiable formula is to split W1 into two equal sizes of U1 and two equal parts of U1 and U2, that is, W1 = (U1, U2). Split W2 and split W2 into two sizes of two sizes and two sizes.

<a id="E217"></a>
**Equation E217 · PDF p.63 · low confidence**

**Original source text:** 相等的部分V1 和V2，即W2 = (V1, V2)。Z1 = (W3, U1, V1), Z2 = (U2, V2)，X11 =

![Original equation E217](assets/equations/E217.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E218"></a>
**Equation E218 · PDF p.63 · low confidence**

**Original source text:** U1⊕U2, X12 = U2⊕V1, X13 = U2⊕W3，X21 = U1⊕V2, X22 = V1⊕V2, X23 = W3⊕V2，

![Original equation E218](assets/equations/E218.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S471"></a>
**Original · PDF p.63:** X31 = U1, X32 = V1, X33 = W3。利用文件索引对称性和用户索引对称性，可得：
**English:** X31 = U1, X32 = U1, U1, X32 = V1, V1, X33 = V3, X33 = W3 = W3. Available: Available, using file index symmsymsymmsymymymymyms for file index indexes and user index syms for user indexes. Available: Available: Available and available: Available: Available using file index indexes and user index symmsymsymsymyms for file index and user index symsymsys for user index syms.

<a id="S472"></a>
**Original · PDF p.63:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 2 2 1 2 3 1 1 1 1 1 1 1 1 1 2 2 1 2 3 2 1 1 1 1 1 1 1 1 1 3 2 1 2 2 3 1 1 1 1 1 1 1 1 1 4 1 2 2 3 2 1 1 1 1 1 1 1 1 1 5 1 2 2 2 3 1 1 1 1 1 1 1 1 1
**English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 2 3 2 1 2 3 1 4 1 2 3 2 1 5 1 2 3 1

<a id="H108"></a>
### 11. 极射线11：F1 = F2 = 2, F3 = 0, M1 = M2 = 2, R(1,1) = R(1,2) = R(1,3) =
**English:** 11. 极射线11：F1 = F2 = 2, F3 = 0, M1 = M2 = 2, R(1,1) = R(1,2) = R(1,3) =

<a id="E219"></a>
**Equation E219 · PDF p.63 · low confidence**

**Original source text:** R(2,1) = R(2,2) = R(2,3) = R(3,1) = R(3,2) = 1, R(3,3) = 0。对应的可达方案为：

![Original equation E219](assets/equations/E219.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S473"></a>
**Original · PDF p.63:** 将W1 拆分为两个大小相等的部分U1 和U2，即W1 = (U1, U2)。将W2 拆分为 两个大小相等的部分V1 和V2，即W2 = (V1, V2)。Z1 = (U1, V1), Z2 = (U2, V2)，
**English:** Split W1 into two equal and equal parts U1 and U2 or W1=(U1, U2) split W2 split into two equal and equal parts V1 and V2 or W2 (V1, V2, V2, Z1 = (U1, V1), Z2 = (U1, V1), Z2 = (U2, V2), Z2 = (U2, V2), Z2 = (U2, V2), Z2 = (U2, V2), V2), V2 and V2 (V2 = W2 = (V1 and V2), W2 = W2 = (V1, V2, V2).

<a id="E220"></a>
**Equation E220 · PDF p.63 · low confidence**

**Original source text:** X11 = U1 ⊕U2, X12 = U2 ⊕V1, X13 = U2，X21 = U1 ⊕V2, X22 = V1 ⊕V2, X23 = V2，

![Original equation E220](assets/equations/E220.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S474"></a>
**Original · PDF p.63:** X31 = U1, X32 = V1, X33 = ϕ。利用文件索引对称性，可得：
**English:** X31 = U1, X32 = U1, X32 = U1, X32 = V1, V1, X33 = X33 = X33 = Xp = thium. Use the symymmimistic symymym , available from file indexing. Available: Available: Available: Available: Available: Available: Available: Available: Available:

<a id="S475"></a>
**Original · PDF p.63:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 0 2 2 2 2 0 1 1 1 1 1 1 1 1 2 2 0 2 2 2 1 1 1 1 0 1 1 1 1
**English:** 序号 F1 F2 F3 M1 M2 R(1,1) R(1,2) R(1,3) R(2,1) R(2,2) R(2,3) R(3,1) R(3,2) R(3,3) 1 0 2 0 1 2 0 2 1 0 1

<a id="E221"></a>
**Equation E221 · PDF p.63 · low confidence**

**Original source text:** 12. 极射线12：F1 = F2 = F3 = 2, M1 = M2 = 3, R(1,1) = R(1,2) = R(1,3) = R(2,1) =

![Original equation E221](assets/equations/E221.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S476"></a>
**Original · PDF p.63:** R(2,2) = R(2,3) = R(3,1) = R(3,2) = R(3,3) = 1。对应的可达方案为：将W1 拆分 为两个大小相等的部分U1 和U2，即W1 = (U1, U2)。将W2 拆分为两个大小相 等的部分V1 和V2，即W2 = (V1, V2)。将W3 拆分为两个大小相等的部分Y1 和
**English:** R(2,2) = R(2) = R(2,2) = R(3, 1) = R(3, 1) = R(3,2) = R(3,3) = R(3,3) = 1. Cor equivalent acable formula is: split W1 into two equal and equal parts U1 and U2 of two equal sizes U1 and U2, that is, W1 = (U1, U2). Split W2 from W2 into two equivalents of sizes of parts V1 and V2 of two equal sizes of parts V1 and V2, that is, W2 = W2 = two equal sizes of parts V1 and V2 and that W2 = two equal sizes of parts Y1 and Y2 and equal sizes Y1 and W3 split into two equally equal sizes of two equal parts Y1 and 5 equals and two equivalent parts of two equivalents of two sizes of two dimensions of parts V1 and V2, that W2 = two equivalents, that W2 = W

<a id="E222"></a>
**Equation E222 · PDF p.63 · low confidence**

**Original source text:** Y2，即W3 = (Y1, Y2)。Z1 = (U1, V1, Y1), Z2 = (U2, V2, Y2)，X11 = U1 ⊕U2, X12 =

![Original equation E222](assets/equations/E222.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-64"></a>
## PDF page 64

<a id="E223"></a>
**Equation E223 · PDF p.64 · low confidence**

**Original source text:** U2 ⊕V1, X13 = U2 ⊕Y1，X21 = U1 ⊕V2, X22 = V1 ⊕V2, X23 = V2 ⊕Y1，X31 =

![Original equation E223](assets/equations/E223.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E224"></a>
**Equation E224 · PDF p.64 · low confidence**

**Original source text:** U1 ⊕Y2, X32 = V1 ⊕Y2, X33 = Y1 ⊕Y2。

![Original equation E224](assets/equations/E224.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S477"></a>
**Original · PDF p.64:** 至此已证明表3.2 中的12 条生成元均可实现，进而通过用户索引对称性和文件索引对 称性，可推出表3.1 中的60 条生成元均可实现。因此，Cconv
**English:** So far it has proved that 12 of the 12 generation elements in table 3.2 in table 3.2 are achievable by all 12 generation elements of the 12 generation elements in table 3.2, and thus by e-symmetry, which can be achieved by e-pu 60 of the 60 generation elements in table 3.1, with user index symmmetability and file index symms of the user index indexes and file index indexes, which can be achieved by rolling out 60 of table 3.1. Therefore, Cconvv is available by the 60 generation elements in table 3.1. Therefore, Cconvv is available for all generation elements in table 3.1.

<a id="H109"></a>
### 14 是可实现的，即所有可达的
**English:** 14 is achievable, that is, all that is available, all that is available, all that is available, all that is achievable and achievable, that is, all that is available and all that is available is all that is available and all that is available is all that is achievable and achievable, all that is available and all that is all available and all that is achievable and all that is all available and available.

<a id="S478"></a>
**Original · PDF p.64:** (F1, F2, F3, M1, M2, R(1,1), R(1,2), R(1,3), R(2,1), R(2,2), R(2,3), R(3,1), R(3,2), R(3,3))
**English:** (F1, F2, F3, M1, M2, R(1,1), R(1,2), R(1,3), R(2,1), R(2,2), R(2,3), R(3,1), R(3,2), R(3,3))

<a id="S479"></a>
**Original · PDF p.64:** 元组构成的14 维区域满足C14 = Cconv
**English:** 14-dimensional area of 14 dimensions of a band of 14 dimensions meets C14 = Ccon 14 = Cconv = Cconvv = C14 = Cconvv = C14 = C14 = Cconkovv = CconvvCconv = CCconv = Cconv of CCqconds of 14 dimensions of area content of 14 dimensions of a band of a group of components of 14 dimensions of C14 = C14 = C14 = CCconvv = CCconvconv = Cconv = Cqq dimensions of CCC dimensions for CC14 = 14 = CCqqs content of 14 = C dimensions for CC content qs of 14 = 14 dimensions of area content of 14 dimensions of a component of 14 dimensions of 14 of a component of

<a id="H110"></a>
### 14 。至此，本文已经完整刻画了完全异构编码缓存
**English:** 14. The text has thus been fully encsiced to complete this text to complete 14.14. This text has now fully encsed encode cache complete full en Complete I isth isththsa isa complete. This text has been enc en enc cache complete. This text has been enced to encsalthsaths en C. This text. This text has thus been fully enc en complete.s the complete ensasasaths complete. complete.

<a id="S480"></a>
**Original · PDF p.64:** 问题中N = 3、K = 2 的场景。
**English:** The problem N = 3, scenes.

<a id="H111"></a>
### 3.5 对比分析
**English:** 3.5 Comparative Analysis 3.5 Comparative Analysis 3.5 Comparative Analysis 3.5 Comparative Analysis 3.5 Comparative Analysis 3.5 Comparative Analysis 3.5 Comparative Analysis Comparison Comparative Analysis 3.5

<a id="S481"></a>
**Original · PDF p.64:** 需要指出的是，就N = 3 文件、K = 2 用户完全异构场景而言，据作者所知，现 有文献中尚无针对该具体场景的完全异构编码缓存方案，因而无法找到可与本文结果逐 条直接对比的研究工作。然而，已有大量研究在文件大小相等、用户缓存容量相等或仅 允许单一维度异构等简化假设下，针对任意N 与K 提出了通用编码方案。由于本文对 N = 3、K = 2 完全异构场景进行了精确容量刻画，所得存储–速率权衡在该具体参数 下已达到信息论意义下的紧致极限；相比之下，通用方案为在广泛参数范围内保持可行 性，通常在具体小规模场景中无法同时逼近所有请求组合对应的最优速率。因此，从理 论上可以预期，本文方案特化至任意具体参数时，其各项速率指标均不劣于通用方案在 该场景下的实例化结果，且在多数参数点上严格优于后者。 为验证上述理论预期，并使不同方案之间具备可比性，本节采取以下对比策略：首 先，将每一个所选通用方案特化至N = 3、K = 2 的参数设定，并在文件大小与缓存容 量等维度上进一步约束至该通用方案所适用的条件；其次，将本文所得生成元在满足上 述同一条件的参数点上进行非负线性组合，使得组合所得的文件大小、缓存容量与被对 比方案完全一致；最后，在这一统一参数点上比较峰值传输速率、平均传输速率及考虑 文件流行度的期望传输速率。需要强调的是，本节对比并非旨在否定通用方案在一般场 景下的价值，这些方案在其所适用的广泛参数范围内各具优势；对比的目的在于通过具 体参数点上的数值比较，验证本文基于精确刻画所构造的编码方案在N = 3、K = 2 场 景下确实达到或超越了现有通用方案特化后的性能，从而印证精确容量刻画相对于通用 可达方案的理论优越性。 下面将本文方案与现有编码方案进行比较。由于许多现有方案未考虑文件大小与缓 存容量完全异构的场景，为进行速率比较，将本文方案特化至这些工作所考虑的同构特 例。 首先考察Maddah-Ali 与Niesen 的工作[29]。该方案假设文件大小相同且缓存容量均 匀，同时考虑了文件具有不同请求流行度的情况。为简化计算，以等概率模型为例进行
**English:** However, it should be noted that, for the simplified scenarios of N = 3, user complete isomer setting, a generic coding scheme has been proposed for any N and K. However, there is a significant amount of research that has been developed under simplified assumptions such as N = 3 documentation, N = 3, user total iso-synthesith scenes. Since there is no complete asymbinial asymbront-coded caches for this particular scenario, as to the authors’ knowledge, there is no complete aste-isomer code-to-sat-code cache caches in the literature, it is not possible to find studies that can be directly contrasted to the results. However, the generic approach, which is feasible within a broad range of parameters, is not usually able to bring all the request combinations of the request at the same time in a specific scenario. As a result, the scenario can be expected to be specially defined to any specific parameters, its storage-rate-rate indicators have reached the limit of this parameter, the current ratio = generic =, the generic X- The next section is not intended to deny the generic options their value in the general setting, which are within their broad parameters that apply within their broad parameters; the purpose of the comparison is to compare the generic options, which are not intended to negate the generic options' value in the general setting, and the advantages of each of these programmes within the broad parameters that apply to them; the purpose of the comparison is to validate, by comparing the values of the values on the parameters that are the same condition above, the combination of the portfolio's document size, the buffer capacity, the size of the buffer capacity and the relative alignment of the package's package with the relative alignment of the match to the relative alignment of the package; and, finally, to compare the peak transmission rate, the average transmission rate of transmission rate, the average transmission rate, and the desired rate of transmission of the document, which is based on the precise drawing, the code formula constructed by the combination of values on the parameters of the body, the size of the document and the completely different size of the buffer capacity, the formula is unique to the same specific case that has been considered under or more than under the existing generic programme, which has the same generic-use of X-size


<a id="pdf-page-65"></a>
## PDF page 65

<a id="H112"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S482"></a>
**Original · PDF p.65:** 比较。文献[29] 中推导出的峰值速率表达式为：
**English:** Compares. The peak rate expression derived from the derived peak rate expression in the literature in is: the peak rate expression derived in the literature ; the following derived in :

<a id="S483"></a>
**Original · PDF p.65:** (
**English:** (

<a id="S484"></a>
**Original · PDF p.65:** }
**English:** }

<a id="S485"></a>
**Original · PDF p.65:** (
**English:** (

<a id="S486"></a>
**Original · PDF p.65:** )
**English:** )

<a id="S487"></a>
**Original · PDF p.65:** )K)
**English:** )K)

<a id="S488"></a>
**Original · PDF p.65:** K ·
**English:** K ·

<a id="S489"></a>
**Original · PDF p.65:** 1 − (
**English:** 1 − (

<a id="S490"></a>
**Original · PDF p.65:** , N
**English:** , N

<a id="S491"></a>
**Original · PDF p.65:** 0 < M ≤N,
**English:** 0 < M ≤N,

<a id="S492"></a>
**Original · PDF p.65:** · min {
**English:** · min {

<a id="S493"></a>
**Original · PDF p.65:** 1 −M N
**English:** 1 −M N

<a id="S494"></a>
**Original · PDF p.65:** N K·M
**English:** N K·M

<a id="S495"></a>
**Original · PDF p.65:** 1 −M N
**English:** 1 −M N

<a id="S496"></a>
**Original · PDF p.65:** K
**English:** K

<a id="S497"></a>
**Original · PDF p.65:**     
**English:**     

<a id="S498"></a>
**Original · PDF p.65:** r(M, N, K) ≜
**English:** r(M, N, K) ≜

<a id="E225"></a>
**Equation E225 · PDF p.65 · low confidence**

**Original source text:** min{N, K} M = 0,

![Original equation E225](assets/equations/E225.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S499"></a>
**Original · PDF p.65:**     0 M > N
**English:**     0 M > N

<a id="S500"></a>
**Original · PDF p.65:** 将该表达式与本文最后一条生成元进行比较。以第12 条生成元为例，取F1 = F2 = F3 = 2 bit，M1 = M2 = 3 bit。参照文献[29] 中的符号，该场景对应N = 3、K = 2，且M 归 一化为1。将N = 3、K = 2、M = 1（满足0 < M ≤N）代入峰值速率表达式：
**English:** Compare this expression to the last of this article's last generation element. Article 12 generation moe for example, takes F1 = = 2 bit = 2 bit, X = 3 bit, and takes F1 = = 2 bit, = 3 bit, using Article 12 generation moe for example. Reference to the symbol in the bi refer to the symbol in , which corresponds to N = 3, and M is singleized to 1. Insert N = 3, , (sati 0 < M ⁇ N) for the peak rate expression for peak velocity e-socation:

<a id="S501"></a>
**Original · PDF p.65:** r(1, 3, 2) = 2 · 2
**English:** r(1, 3, 2) = 2 · 2

<a id="S502"></a>
**Original · PDF p.65:** 3 · 5 6 = 10 9
**English:** 3 · 5 6 = 10 9

<a id="S503"></a>
**Original · PDF p.65:** 换言之，对于该场景，文献[29] 中方案的传输速率为10
**English:** In other words, for the scene, the transmission rate of 10 per 10 transmission speed of 10 per 10 transmission rate of the programme in the literature programme [29] in [29] in [29] is 10 per 10 transmission speed rate of 10 per 10 transmission rate for the scene.

<a id="H113"></a>
### 9 bit。然而，在本文所推导的情
**English:** 9 bit. However, the circumstances that are derived in this text, however, are derived in this , here the , the genation, are, however, in this , the case here.

<a id="S504"></a>
**Original · PDF p.65:** 形中，无论具体需求模式如何，仅需1 bit。这清晰地表明本文所提编码方案带来了性能 提升。此外，即使在考虑文件具有不同请求流行度的场景下，本文方案仍优于文献[29] 中的方案。 下面考察Ibrahim 等人的工作[52]，该工作处理的是用户缓存容量异构而文件大小 相同的场景。在文献[52] 的注记6（Remark 6）中，给出了峰值传输速率的理论下界 （K = 2）为：
**English:** In this form, however specific the demand pattern is specified, only 1 bit is needed. This clearly indicates that the coded program presented here has brought about performance enhancement. , even in the context of considering the document with different requests for more than the one in , even when considering the context where the document has different requests for more than in the literature . The following is a review of Ibrahim et al. et al.’s work , which deals with the user cake capacity assi the astomer of the ass of the user’s buffer capacity and the same size of the document. In the note 6 (Remark 6) to the literature , the theoretical lower limit of the peak transmission rate ( ) was given as follows:

<a id="S505"></a>
**Original · PDF p.65:** R∗
**English:** R∗

<a id="E226"></a>
**Equation E226 · PDF p.65 · low confidence**

**Original source text:** worst(m) = max {2 −2m1 −m2, 1 −m1} .

![Original equation E226](assets/equations/E226.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S506"></a>
**Original · PDF p.65:** 为说明这一点，以简单示例验证：设F1 = F2 = F3 = 3 bit，M1 = 2 bit，M2 = 4 bit。归 一化后，得m1 = 2
**English:** This is illustrated by a simple example, validated to this effect, using a simple example: set F1 = = 3 bit = 3 bit, ZZt, , , which is validated to illustrate this point. After uniization, get m1 = 2 = 2 m1 = 2 = 2 = 2 = m1 = 2 = 2 = m1 = 2 = 2 Z X = 3 bit, 3 bit, Z X. After uniization, the sum uniation is uniated and the sum m1 = 2 = 2 = 2 = 2 X02 Z X 2 X Z X, which is, and is a simple to be this is for

<a id="S507"></a>
**Original · PDF p.65:** 9，m2 = 4 9。将归一化值代入上述表达式，可得文献[52] 针对此场景
**English:** The uniinkized values are added to the expression above to be added to the expression. The available literature from the available literature is used for this scenario.

<a id="S508"></a>
**Original · PDF p.65:** 的峰值传输速率为R∗
**English:** The peak transmission rate of transmission speed of transmission at the peak transmission speed of transmission rate of the peak transmission rate of % of the % of the % of the % of the % of the peak transmission speed of transmission of r ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R*R*R*R*R*R*R* R* R* R * R / , peak transmission rate of transmission speed at R velocity of the peak transmission speed of transmission at R ⁇ R ⁇ R* R* R* R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R

<a id="S509"></a>
**Original · PDF p.65:** worst = 10
**English:** worst = 10

<a id="H114"></a>
### 3 。随后，基于本文所得生成元构造该场景。具体而言，通
**English:** 3 。随后，基于本文所得Generators构造该场景。具体而言，通

<a id="S510"></a>
**Original · PDF p.65:** 过系数匹配前五维的值，识别最优向量以最小化最大传输速率。经计算，选取生成元向 量(1, 1, 1, 2, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1) 与生成元向量(1, 1, 1, 0, 2, 1, 1, 1, 1, 1, 1, 1, 1, 1) 的2 倍 进行线性组合，叠加后得到向量(3, 3, 3, 2, 4, 3, 3, 3, 3, 3, 3, 3, 3, 3)。不难看出，采用本文 编码方案，此场景的峰值传输速率为3 bit，相较于文献[52] 的10
**English:** The coefficient matches the value of the first five dimensions, identifying the best vector to minimize the maximum transmission rate. Calculated, selection is made to generate a meta vector (1, 1, 1, 1, 2, 2, 2, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1) and to generate a met vector (1, 1, 1, 0, 2, 2, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1) by identifying the best and best vector to minimize the maximum transmission rate. Calculated, selected, selected, selected, generated a meta vector volume (1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1 line, 1 linear combination, and added to a vector (3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3 and 3 with the en this code, the coding program, the

<a id="S511"></a>
**Original · PDF p.65:** 3 bit 有所提升。
**English:** 3 bit bits up.

<a id="S512"></a>
**Original · PDF p.65:** 下面考察Ibrahim 等人的工作[52]。该工作所考虑的编码缓存场景要求各文件大小相 等，但允许不同用户的本地缓存容量互不相同，从而刻画的是用户缓存容量单一维度异 构的情形。为将其结果与本文结论在相同参数点上进行比较，将N = 3、K = 2 的通用 参数特化至该工作所适用的条件，即令F1 = F2 = F3 = F，同时保留M1̸ = M2 的缓存 容量异构特征。 文献[52] 的注记6 针对K = 2 用户场景，以归一化形式给出了峰值传输速率的理 论下界：
**English:** The following is a review of the work of Ibrahim et al. , . The code cache scenario considered for this work is to be examined below. The code cache scenario that is considered for this work requires documents of different sizes and sizes, but allows different local crecuage capacity to vary from user to user, allowing different local crecubs to differ, so that the user ' s crea cake capacity is cartuned a single dimension of a single dimension. To compare the results with the conclusions of this paper at the same parameter point, the generic parameters of N=3, , were specially adapted to the conditions applicable to the work, namely F1 = = F, while preserving the buffer capacity properties of M1 ⁇ = M2 while preserving the buffer capacity properties of M1 ⁇ M2

<a id="S513"></a>
**Original · PDF p.65:** {
**English:** {

<a id="S514"></a>
**Original · PDF p.65:** R∗
**English:** R∗

<a id="S515"></a>
**Original · PDF p.65:** ,
**English:** ,

<a id="S516"></a>
**Original · PDF p.65:** 2 −2m1 −m2, 1 −m1 }
**English:** 2 −2m1 −m2, 1 −m1 }

<a id="S517"></a>
**Original · PDF p.65:** worst(m) = max
**English:** worst(m) = max

<a id="S518"></a>
**Original · PDF p.65:** 其中m = (m1, m2)，mk ≜Mk/(NF) 为用户k 的归一化缓存容量，速率R∗
**English:** of which mm = (m1, m2), mk ⁇ Mk/(NF) mk ⁇ Mk/(NF) is the normalizedised cache capacity of user k for user k, at R*R ⁇ R ⁇ R ⁇ rate R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ R ⁇ Rk = (m1, m1, m2), mm=(m1, m2), mk ⁇ ⁇ M2(NF) for user k

<a id="S519"></a>
**Original · PDF p.65:** worst 以单个
**English:** World as a single

<a id="S520"></a>
**Original · PDF p.65:** 文件大小F 为归一化基准。为具体说明该下界的取值，以如下参数点为例：取文件大小
**English:** The file size and file size F of the file size and size F is the basis for the uniization of the uniization baseline. To specify the value to be used to value the lower boundary below this boundary, the following parameter point is the example of the argument point: take the file size of the file. For example the parameter point: Take the file size. The number of file size of the file size for the file size F is the basis for the uniization. To specify the value to the lower boundary below this lower boundary, the argument is the parameter point: the parameter point: to the example: to take the argument point: to the file size to take the file size to the file size file. The file size


<a id="pdf-page-66"></a>
## PDF page 66

<a id="S521"></a>
**Original · PDF p.66:** F1 = F2 = F3 = 3 bit，用户缓存容量M1 = 2 bit、M2 = 4 bit。此时N = 3、F = 3，归一 化后可得m1 = 2
**English:** ⁇ = = , user-cache capacity M1 = 2 bit = 2 bit, , user-cache capacity M1 = 2 bit, . At this time N = 3, is N = 3, , after uniization, available m1 = 2 = 2 = 2 1 = 2 = 2 1 Z , user-c Cache capacity M1 = 2 bit, Z X. N = 3, at N = 3, Z X 3, n at N = 3, Z X 00000003 Z X, at this M1 is after = m1 after = m 1 after =

<a id="S522"></a>
**Original · PDF p.66:** 9、m2 = 4 9。将其代入上式可得
**English:** 9, m2 = 4,9.

<a id="S523"></a>
**Original · PDF p.66:** {
**English:** {

<a id="S524"></a>
**Original · PDF p.66:** R∗
**English:** R∗

<a id="S525"></a>
**Original · PDF p.66:** = 10
**English:** = 10

<a id="S526"></a>
**Original · PDF p.66:** worst = max
**English:** worst = max

<a id="S527"></a>
**Original · PDF p.66:** 2 −4 9 −4 9, 1 −2 9 }
**English:** 2 −4 9 −4 9, 1 −2 9 }

<a id="H115"></a>
### 9 ,
**English:** 9 ,

<a id="S528"></a>
**Original · PDF p.66:** 对应实际传输速率为R∗
**English:** Cored actual transmission speed of transmission rate at the corresponding actual transmission rate at R*R*R*R*R*R*R*R*R*R* R*R* R*

<a id="S529"></a>
**Original · PDF p.66:** worst · F = 10
**English:** worst · F = 10

<a id="H116"></a>
### 3 bit。
**English:** 3 bit。

<a id="S530"></a>
**Original · PDF p.66:** 下面基于本文所得生成元求解同一参数点上的最优峰值传输速率。本文第3.3 节已 证明，任意可达的14 维参数–速率元组均可表示为表3.1 中60 条生成元{vi}60
**English:** The following is a search based on the generation of the generated metadata generated by this document to solve the optimal peak transmission rate of the most prevailing transmission rate on the same parameter point at the same argument point based on the most prevailing yielding met by the generation met here to solve the most prevailing transmission rate of the most prevailing peak transmission rate at the same argument point. Section 3.3 of this paper has proven that any 14-dimensional 14-dimensional parameters - rate band of 14 dimensions - rate band of any available can be expressed as 60-E 60-organ {vi ⁇ 60} 60-E 60-EX-EX-E 60 {vi ⁇ 60} 60-EX 60-E 60-EX in Table 3.1 in table 3.1. 3.1.

<a id="S531"></a>
**Original · PDF p.66:** i=1 的非负
**English:** i = i= i= i=1 non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non-ne non- negative not

<a id="S532"></a>
**Original · PDF p.66:** 线性组合。因此，给定目标参数(F1, F2, F3, M1, M2) = (3, 3, 3, 2, 4)，以峰值传输速率最 小化为目标的求解问题可表述为如下线性规划：
**English:** Linear grouping. So, the resolution question with the goal of minimizing the peak transmission rate of transmission at the linear combination. The given target parameter (F1, F2, F3, F3, M1, M1, M2) = (3, 3, 3, 3, 3, 2, 2, 2, 4) = (3, 3, 3, 3, 2, 2, 4, 4) can be expressed as linear planning as follows: linear planning: linear planning: as follows: linear planning:

<a id="H117"></a>
### 60 ∑
**English:** 60 ∑

<a id="S533"></a>
**Original · PDF p.66:** λi vi,d
**English:** λi vi,d

<a id="E227"></a>
**Equation E227 · PDF p.66 · low confidence**

**Original source text:** d∈[1:3]2

![Original equation E227](assets/equations/E227.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S534"></a>
**Original · PDF p.66:** min λ1,...,λ60≥0 max
**English:** min λ1,...,λ60≥0 max

<a id="S535"></a>
**Original · PDF p.66:** i=1
**English:** i=1

<a id="H118"></a>
### 60 ∑
**English:** 60 ∑

<a id="S536"></a>
**Original · PDF p.66:** s.t.
**English:** s.t.

<a id="E228"></a>
**Equation E228 · PDF p.66 · low confidence**

**Original source text:** λi vi,j = pj, j = 1, . . . , 5,

![Original equation E228](assets/equations/E228.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S537"></a>
**Original · PDF p.66:** i=1
**English:** i=1

<a id="S538"></a>
**Original · PDF p.66:** 其中p = (3, 3, 3, 2, 4) 为目标参数向量的前五维，vi,j 为第i 条生成元的第j 维分量， vi,d 则表示其对应请求组合d 的传输速率分量。求解该线性规划可得，当取表3.1 中 第31 条生成元v31 = (1, 1, 1, 2, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1) 以系数1、第32 条生成元v32 = (1, 1, 1, 0, 2, 1, 1, 1, 1, 1, 1, 1, 1, 1) 以系数2 进行线性组合时，所得叠加向量为
**English:** p = (3, 3, 3, 3, 2, 4, 4) of the first five-dimensionals, vi, j, j of the j-dimensional fraction, vi, the mass of the J dimension, vi, d, which is the required mass of the required massd. The line planning is available for the purpose of decipt solveling this line planning when the line planning is available, in Table 3.1, table 3.1, table 31 produces v31 = (1, 1, 1, 1, 2, 2, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1) by coefficient 1, 32, by factor = 1 factor , 32, by factor = & 32, by factor = @ @ @v32 = (1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1) by factor 2, when the line 2 is used as a factor, when the column composition is formed at a point of recum added to the vector of cum added cum . = (1,1, 1, 1, 1, 1, 1, 1, 1, 1,1,1,1,1,1,1,1,1,1,1,1, 1, 1, 1, 1, 1, 1, 1, 1, 1,

<a id="S539"></a>
**Original · PDF p.66:** v31 + 2v32 = (3, 3, 3, 2, 4, 3, 3, 3, 3, 3, 3, 3, 3, 3),
**English:** v31 + 2v32 = (3, 3, 3, 2, 4, 3, 3, 3, 3, 3, 3, 3, 3, 3),

<a id="S540"></a>
**Original · PDF p.66:** 其前五维恰与目标参数一致，后九维对应各请求组合的传输速率分量均等于3 bit。由此 可知，在该参数点上，本文方案对任意请求组合d 均仅需传输3 bit，故峰值传输速率为 Rworst = 3 bit。 将两者数值进行比较：在文件大小相等、缓存容量异构的相同参数点(F, M1, M2) = (3, 2, 4) 上，文献[52] 所给下界在该场景下的实例化值为10
**English:** Its top five-dimensional qcea is consistent with the target parameter, and its last nine-dimensionals correspond to the request combinations with a transmission rate of equals the same transmission rate of 3 bits of 3 bit. It follows that at this parameter point, it is known that this program only has to transmit 3 bits for any request combinationdd requests only. The peak transmission rate is . The peak transmission rate is therefore . Compare the two values: the same argument point (F, M1, M2) = (3, 2, 4, 4) on the file size equal to the same, the siomer of the cache capacity is the same parameter point (F, M1, M2) = (3, 2, 4) on the lower side of the background, given by the literature , which gives an example conversion value of 10 below the scene, at the lower end of the scene, at the file size equal in the same size, the same parameter point (F, M1, M1, M2) = (3, 2, 4) = (3, 2, 4) on the lower dimension of the lower area given by

<a id="H119"></a>
### 3 bit，而本文方案的实际可达
**English:** 3 bit, which is actually within the actual reach of the programme of this paper programme, and the actual availability of the programme of this paper.

<a id="S541"></a>
**Original · PDF p.66:** 峰值速率为3 bit，后者严格低于前者。上述结果再次印证了3.3 节的理论预期：在N = 3、 K = 2 具体参数点上，基于精确容量刻画所构造的编码方案严格优于现有通用方案的特 化结果。 下面考察一篇关注文件大小异构而用户缓存容量同构的工作[53]。该工作中文件大 小满足F1 = 2F2 = 4F3，且满足约束F1 + F2 + F3 ≥2M。以F1 = 8 bit，F2 = 4 bit， F3 = 2 bit，M1 = M2 = 7 bit 为例，采用文献[53] 中的编码方案，峰值传输速率Rworst 为 6 bit。相比之下，基于本文所得生成元，构造向量(8, 4, 2, 7, 7, 4, 4, 4, 4, 2, 2, 4, 2, 1)，其峰 值传输速率仅为4 bit，较文献[53] 有所提升。 下面考察Tang 等人的工作[53]。该工作所考虑的编码缓存场景要求各用户本地缓存 容量相等，但允许不同文件的大小互不相同，从而刻画的是文件大小单一维度异构的情 形。为将其结果与本文结论在相同参数点上进行比较，将N = 3、K = 2 的通用参数特
**English:** The peak speed rate is 3 bit, which is a strictly lower than the former. The above results again confirm the theoretical expectation in section 3.3, which is the following: on the specific parameter point N = 3, , the coded programme based on precise capacity encing is constructed is a strict and strict superior to the specific results of the existing generic programmes. The following is a review of a coding programme focused on the sithims of the document size and the user's buffer capacity is also constructed with the equivalent of work [53] -X-X-X- , 7 bits, for example, using the code programme in the document -X-X- , the peak transmission rate Rwot = 6 bit, the number of items produced in this document, the amount of t-contweed units (8, 4, 2, the number of items, the same sizes of items, the sizes of items For the purpose of comparing the results with the conclusions of this paper to the same parameter point in comparison with the conclusions of this paper, the General Para parameters of N = 3 and for the purpose of comparing the results with the same parameter point in comparison with the conclusions of this paper, the General Para parameters of N = 3, for the purpose of comparing N = 3, General Para Artrads of N = 3, for the purpose of comparing the results with the conclusions of this paper at the same parameter point in comparison with the same parameter point in the same parameter for the same parameter point, for the purposes of comparing the results with the same parameter point in the same parameter for the same conclusion, the N = N = 3, General Para Special at N = 3, Z = 3, Z X


<a id="pdf-page-67"></a>
## PDF page 67

<a id="H120"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S542"></a>
**Original · PDF p.67:** 化至该工作所适用的条件，即令M1 = M2 = M，同时保留F1̸ = F2̸ = F3 的文件大小异 构特征。 文献[53] 针对上述场景，给出了其编码方案所适用的文件大小比例与可行性约束， 即F1 = 2F2 = 4F3 以及F1 + F2 + F3 ≥2M，并在该条件下给出了相应的峰值传输速 率表达式。为具体说明该表达式的取值，以如下参数点为例：取文件大小F1 = 8 bit、 F2 = 4 bit、F3 = 2 bit，用户缓存容量M1 = M2 = 7 bit，可验证F1 = 2F2 = 4F3 及 F1 + F2 + F3 = 14 = 2M 均成立。在此参数点上应用文献[53] 所提编码方案，可得峰值 传输速率为
**English:** For the above scenario, the document [53] gives the limits of size and feasibility of the document size and feasibility of the coded program applicable to the site, i.e. F1 = 2F2 = 4F3 = 4F3 and F1 + F2 + F3 ff 3 ~ 2M3 and F1 + F1 + F2 + F3 ~ 2M, and the corresponding peak transmission rate expression given under the conditions. To specify the extraction value of the expression, the following parameter points are used as examples: take the file size and F1 = 8bit, -X-X-X- Z-M1 = , F1 = 2F2 = 4F3 and F1 + F2 + X 2M = 2 M. The applicable data for this parameter, using the possible transmission rate of the code X, which is available, the transmission rate of the maximum rate of X 6 Z-

<a id="E229"></a>
**Equation E229 · PDF p.67 · low confidence**

**Original source text:** R[17]

![Original equation E229](assets/equations/E229.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S543"></a>
**Original · PDF p.67:** worst = 6 bit.
**English:** worst = 6 bit.

<a id="S544"></a>
**Original · PDF p.67:** 下面基于本文所得生成元求解同一参数点上的最优峰值传输速率。由第3.3 节的结 论，任意可达的14 维参数–速率元组均可表示为表3.1 中60 条生成元{vi}60
**English:** The following is based on the generation of the generated metadata generated by this document to solve the optimal peak transmission rate at the most prevailing rate of transfer on the same parameter point of the same argument point based on the most prevailing yielding met by the generation met to this document. The 14-dimensional parameters of any 14 dimensions - rate band of any 14 dimensions - a band of the rate of a band of the arbitrary 14 dimensions available can be expressed, at the conclusion of section 3.3, as 60 of the 60-line generation {vi ⁇ 60}60 {60} 60 & 60 of table 3.1.

<a id="S545"></a>
**Original · PDF p.67:** i=1 的非负线
**English:** Non-ne non-neo non-neoline = i= 1 non-non-ne non-neoline = 1 non-non-ne non-neoline = 1 non-non-ne non-neoline = 1 non-non-neoline = 1 = 1 non-non-non-ne non-ne non-ne non-ne non-unine line = 1 = 1 non-non-non-non-unine = 1 = 1 non-non-non-unine = 1 = 1 non-non-non-non-non-unine line = 1 = 1 = 1 non-non-unine line = i = 1 = 1 non-non-unine uni = 1 = 1 =1 non-non-non-unine line uni = 1 =1 non-not uni = = 1 =1 non-not uni = 1 = 1 =1 non-not % not-not = 1 = 1

<a id="S546"></a>
**Original · PDF p.67:** 性组合。因此，给定目标参数(F1, F2, F3, M1, M2) = (8, 4, 2, 7, 7)，以峰值传输速率最小 化为目标的求解问题可表述为如下线性规划：
**English:** . So, the resolution question with the goal of minimal transmission speed of peak transmission speeds is expressed as a linear plan as follows: linear planning: Linear planning:

<a id="H121"></a>
### 60 ∑
**English:** 60 ∑

<a id="S547"></a>
**Original · PDF p.67:** λi vi,d
**English:** λi vi,d

<a id="E230"></a>
**Equation E230 · PDF p.67 · low confidence**

**Original source text:** d∈[1:3]2

![Original equation E230](assets/equations/E230.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S548"></a>
**Original · PDF p.67:** min λ1,...,λ60≥0 max
**English:** min λ1,...,λ60≥0 max

<a id="S549"></a>
**Original · PDF p.67:** i=1
**English:** i=1

<a id="H122"></a>
### 60 ∑
**English:** 60 ∑

<a id="S550"></a>
**Original · PDF p.67:** s.t.
**English:** s.t.

<a id="E231"></a>
**Equation E231 · PDF p.67 · low confidence**

**Original source text:** λi vi,j = pj, j = 1, . . . , 5,

![Original equation E231](assets/equations/E231.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S551"></a>
**Original · PDF p.67:** i=1
**English:** i=1

<a id="S552"></a>
**Original · PDF p.67:** 其中p = (8, 4, 2, 7, 7) 为目标参数向量的前五维，vi,j 为第i 条生成元的第j 维分量，vi,d 则表示其对应请求组合d 的传输速率分量。求解该线性规划可得一组非负系数{λ∗
**English:** p = (8,4, 2, 2, 7, 7, 7) of which p = (8,4, 4, 2, 7) is the first five of the five-dimensional, vi, vi, j the j-d-d of the j-d-d, v,d, the j-d of the mass of the j-d-d dimension of the mass that generates the element of the mass that the element of the mass of the article of i is generated for the article of i is, v, v, and the d indicates the amount of the transmission rate of the transfer rate of the share of the transmission to the requested groupd in response to the request. The line planning can be solved by a non-ne { ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ negative set of non-ne ⁇ ⁇ non-ne factors of the non-ne factors of the linear planning group.

<a id="S553"></a>
**Original · PDF p.67:** i }，其
**English:** ⁇ , i ⁇ ⁇ , ⁇ , ⁇ , ⁇ , ⁇ , ⁇ , ⁇ , ⁇ , ⁇ , ⁇ ⁇ , ⁇ , ⁇ ⁇ , ⁇ ⁇ , ⁇ ⁇ , ⁇ ⁇ , ⁇ ⁇ ⁇ , ⁇ ⁇ ⁇ ⁇ , ⁇ ⁇ ⁇ , ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ , ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ , ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ , ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇

<a id="S554"></a>
**Original · PDF p.67:** 对应的14 维叠加向量为
**English:** Cor equivalent of 14 of the corresponding 14-dimensional, added-and-ac 14-dimensional, and added 14-dimensional, super-sixth, and a vector of 14-dimensional, and added addition-and-and-transes to the corresponding 14-dimensional 14-dimensional, and 14-dimensional, six-dimensional, super-acs added-ac 14-dimensional, and-acic vector.

<a id="H123"></a>
### 60 ∑
**English:** 60 ∑

<a id="S555"></a>
**Original · PDF p.67:** λ∗ i vi = (8, 4, 2, 7, 7, 4, 4, 4, 4, 2, 2, 4, 2, 1), i=1
**English:** λ∗ i vi = (8, 4, 2, 7, 7, 4, 4, 4, 4, 2, 2, 4, 2, 1), i=1

<a id="S556"></a>
**Original · PDF p.67:** 其前五维恰与目标参数一致，后九维依次给出了九种请求组合d ∈[1 : 3]2 所对应的传 输速率Rd。从各分量的取值可观察到：当至少一位用户请求大文件W1 时，所需传输速 率为4 bit；当两位用户均请求中等大小文件W2 或其中一位请求W2、另一位请求更小 的W3 时，所需传输速率降至2 bit；仅当两位用户均请求最小文件W3 时，传输速率最 低，为1 bit。九个分量的最大值即为峰值传输速率Rworst = 4 bit。 将两者数值进行比较：在文件大小异构、缓存容量同构的相同参数点(F1, F2, F3, M) = (8, 4, 2, 7) 上，文献[53] 方案的峰值传输速率为6 bit，而本文方案的实际可达峰值速率为 4 bit，后者严格低于前者。上述结果再次印证了3.3 节的理论预期：在N = 3、K = 2 具 体参数点上，基于精确容量刻画所构造的编码方案严格优于现有通用方案的特化结果。 下面关注文件具有不同请求流行度的场景。文献[54] 研究了用户对不同文件具有 不同偏好的情况。设F1 = F2 = F3 = 1 bit，M1 = M2 = 1 bit，用户1 对三个文件的请求 概率为[0.2, 0.3, 0.5]，用户2 的请求概率为[0.5, 0.3, 0.2]。文献[54] 中方案实现的速率为
**English:** The first five dimensions of the system are consistent with the target parameters, and the next nine dimensions give the corresponding transmission rate of Red, which is the corresponding of the nine request combinationsd d ⁇ [1]: 3]2 and the corresponding transmission rate of the nine requests. The extraction values from each fraction are observed: when at least one user requests a large file W1 file, the required transmission rate is 4 bit, the required speed of transmission rate is 4 bit, when at least one user requests a large file W1 file, the two users request either medium size W2 or one of the two medium sizes of the document W2 or one of the two medium size W3 requests a smaller W2 and another smaller W3 request, the transmission rate is reduced to 2 bits; when only two users request a minimum W3 file for the minimum, the transmission rate is lowest, at 1 bit. The nine-cents are the maximum transmission rate of the maximum = 4 bit. F1 = = = 1 bit, = 1 bit = 1 bit, user 1 request for three files


<a id="pdf-page-68"></a>
## PDF page 68

<a id="H124"></a>
### 1.5 bit（对九种请求组合所需速率按概率加权的期望值）。基于本文所得生成元，构造向
**English:** 1.5 bit（对九种请求组合所需速率按概率加权的期望值）。基于本文所得Generators，构造向

<a id="S557"></a>
**Original · PDF p.68:** 量(1, 1, 1, 1, 1, 1, 2, 1, 2, 1, 1, 1, 1, 0)，计算期望速率为1.11 bit，同样具有优势。
**English:** The same advantage is also given in calculating the calculated rate of expected speed of 1.11 bit, calculated at 1.11 bit, or the 1.11 bit rate of 1.11 bit, of the volume (1, 1, 1, 1, 1, 1, 1, 1, 2, 2, 1, 2, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0), which calculates the desired rate of velocity at 1.11 bit, which is calculated at a rate of 1.11 bit, which is calculated at a rate of 1.11 bit, calculated.

<a id="S558"></a>
**Original · PDF p.68:** 进而考察文献[55]，该文关注任意文件流行度下的编码缓存方案。仍以示例说明： 设F1 = F2 = F3 = 2 bit，M1 = M2 = 3 bit，三个文件的流行度为[0.8, 0.1, 0.1]。基于文 献[55] 中的定理1 和定理2，可推导出此情形的理论下界为0.2727（已归一化），对应 本例为0.5454 bit；归一化理论上界为0.3，本例中等于0.6 bit。根据文献[55] 中的编码 方案，用户1 和用户2 分别缓存最流行文件（即文件1）的完整内容，再随机存储文件
**English:** The literature is then examined in , which concerns the encode cache program under the prevalence of any random document. Still, the example is given: F1 = = 2 bit, = 2 bit, M1 = M2 = 3 bit, three documents have a popular prevalence of [0.08, 0.1, 0.1, 0.1, 0.1.1]. The rationale 1 and the rationale 2 in , based on the text, which gives the rationale for the rationale of the rationale 1 and 2 in , which deduces the theoretical lower of the situation to 0.2272727 (remonized) corresponding to 0.55454bit; in the theory of singleization to 0.3, the case equal 0.6 bit. According to the code in the literature , user 1 and user 2 respectively, the complete content of the most popular documents (i. document 1) is stored separately, the random storage of the most popular documents (i) and random storage files 2 is stored, respectively, the user 1 and the user

<a id="H125"></a>
### 2 内容的一半，加权平均速率归一化后为0.2875。相比之下，基于本文所得生成元，以
**English:** 2 内容的一半，加权平均速率归一化后为0.2875。相比之下，基于本文所得Generators，以

<a id="S559"></a>
**Original · PDF p.68:** 最小化加权期望速率为目标构造方案，得到向量(2, 2, 2, 3, 3, 0, 2, 1, 1, 2, 2, 2, 3, 2)，加权 平均速率为0.57 bit，对应归一化值为0.285。不难发现，本文方案在除所有用户缓存完 整文件1 之外的部分实现了更优的设计。
**English:** the weighted expectations rate of the target tectonic target solution with a target tectonic programme with a vector (2, 2, 2, 2, 2, 3, 3, 3, 3, 0, 2, 1, 1, 1, 2, 2, 2, 2, 2, 2, 3, 2, 2, 3, 2), weighted, average speed of 0.57 bit, weighted, weighted average speed of 0.57 bit, corresponding to a re-didensation value of 0.285. It is not hard to find that this programme has been better designed in parts other than the entire file 1 except all users cake-out-of-the-complete file.

<a id="S560"></a>
**Original · PDF p.68:** 文献[56] 研究了文件-缓存同构下任意文件流行度的编码缓存方案。仍沿用F1 = F2 = F3 = 3 bit、M1 = M2 = 2 bit 的示例：文献[56] 中方案的速率为0.7875 bit，而本文 方案仅需0.57 bit，可见本文方案具有优势。
**English:** The CL C Cache Program for the file-cache of any file prevalence under the CacheS Conduce study. The F1 = = 3 bit , = 2 bit example is still used: the rate of the programme in the literature is 0.77875 bit, while the solution is only 0.57 bit, which is only 0.57 bit, which is considered to be the preferred option.

<a id="S561"></a>
**Original · PDF p.68:** 综合上述比较可以看出，本文通过生成元的线性组合构建编码方案的方法优于现有 替代方案。值得注意的是，通过生成元的不同线性组合可以构造多种方案，需根据实际 关注的特定速率指标选取对应方案。例如，当优先考虑峰值传输速率时，选取后九个维 度中最大值最小的方案；若存在文件流行度差异，则选取最小化期望速率的方案——该 期望速率由九种请求组合所需速率按概率加权计算得到。综上，当选取最优方案时，本 文方法均优于现有替代方案。
**English:** A synthesis of the above comparisons shows that the method of constructing the coding formula through linear combinations of the generation of meta-mets is better than the existing alternatives. It is worth noting that the various options can be constructed through different linear combinations of the generation of the metas through different linear combinations of linear sets of the necessary elements, and that the corresponding options are selected based on specific rate of actual concern specific rate indicators of interest. For example, when the peak transmission rate is given priority, the option of selecting the smallestest of the top nine dimensions of the last nine dimensions is selected when the highest transmission rate is given priority; if there are differences in document prevalence, the option of opting for the least reduced desired rate of expectation rate is chosen - the rate of expectation rate is calculated by weighting the pro probative weight of the rate required for the nine request combinations. On the basis of this, when the best-best option is selected, the method is preferred over the available alternative.

<a id="H126"></a>
### 3.6 本章小结
**English:** 3.6 Chapter summary

<a id="S562"></a>
**Original · PDF p.68:** 本章研究了N = 3、K = 2 完全异构编码缓存问题，精确刻画了由所有可达的文件 大小、缓存容量与传输速率元组构成的14 维区域C14。
**English:** This chapter examines the full asi iso-siso-siso-sysiso-cosm C C14 of the 14-dimensional area C14, which is a 14-dimensional area of C14, consisting of a set of Quan C14s of all available file sizes, cache capacity and transmission rate of transmission rate and velocity of transmission, which is a complete asiths-sysysithsysyscopic cache N = 3, , which examines the problem of a complete asi-siths encom cache.

<a id="S563"></a>
**Original · PDF p.68:** 在方法上，首先通过分析香农型不等式及编码与解码约束，推导出86 个去对称化 的紧致不等式，经由文件索引对称性和用户索引对称性扩展后，得到刻画Cconv
**English:** , first of all, by analysing the hygnoon-type heterogeno-altino-altino-variant variations and coding and decoding constraints, the method is first used to de-exipolize 86 de-sym symmm symmmmmetry of 86 de-sym symmmms varying by analysing the hynkovvv-symmms and user index symsymsymsyms for file index syms and user index indexes, and then by analysing the coding and decoding constraints of the Shannono-gnogon-type differences and code and decoding constraints, and by first, by first, by analysing the coding and decoding constraints, the encconvv of Cconv Cconvs, the enccs were carc Ccon Ccons, the syms sym syms and the symsysysys of the sys and the sysy

<a id="H127"></a>
### 14 的完整
**English:** 14 complete 14 as complete

<a id="S564"></a>
**Original · PDF p.68:** H-表示。随后利用cddlib 的面点转换算法，将其转换为V-表示，求得全部60 条生成元 （对应12 条去对称化基础生成元）。
**English:** H-expressing. The face-point conversion algorithm of cddlib is then converted to V-i-sin, using the face-point conversion algorithm of cdddlib, to use the face-point conversion algorithm of cddlib to convert it to V-in the sense that it is all 60 of the 60 generation elements (which corresponds to 12 to the base to desymsymsyms to generate the meta-equis corresponding to 12 to the base to desymsymization).

<a id="S565"></a>
**Original · PDF p.68:** 在结果上，本章对所有60 条生成元逐一构造了可实现的编码方案，并对86 个基础 不等式给出了严格的信息论证明，最终证明C14 = Cconv
**English:** In the outcome, this chapter concludes with a realistic encoding formula constructed for all 60 Article 60 generation elements, with all 60 generation elements, each by 60 generation elements, and a rigorous informational certificate of strict information on 86 basis differences, with a strict information level of 86 basis variations, which ultimately demonstrates C14 = Cconkovv = Cconv = C14 = Cconvv = Cconv = Cconv = C14 = Cconv = Cconv = strict information certificate of information for 86 basis & 86 basis & strict information equid information proof of final proof C14 = C14 = Cconvv = Cconv = Cconv = Cconv & Cconv & C & information certificate C14 = Cconv = Cconv = Cconv & Cconv mod the chapter in this chapter, which, in this chapter, as the outcome, this chapter, this chapter, this chapter, this chapter, which this chapter, which this chapter, this chapter, which this chapter, this chapter 60 Article

<a id="H128"></a>
### 14 ，即完整解决了该问题的精确容
**English:** 14, the precise and precise conceic of the precise and precise accommodation which has solved the problem in its entirety and in its complete solution, has solved the problem in its entirety and in its entirety.

<a id="S566"></a>
**Original · PDF p.68:** 量刻画。此外，与文献[29]–[56] 中现有方案的比较表明，基于生成元线性组合构建的 编码方案在峰值传输速率和期望速率等多种指标下均具有一定优势。
**English:** In addition, a comparison with the existing programmes in the literature - - shows that code-code options based on generating metaline line-based combinations have a certain advantage under a variety of indicators such as peak transmission rates and expected rates of speed of expectation.


<a id="pdf-page-69"></a>
## PDF page 69

<a id="H129"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="H130"></a>
### 3.A 逆定理证明
**English:** 3.A Converse proof

<a id="S567"></a>
**Original · PDF p.69:** 本节将完成第3.3节所列不等式组的证明，并说明如何利用文件索引对称性和用户 索引对称性，从所证明的不等式推导出相应派生不等式的正确性，进而证明所有用于描 述N = 3、K = 2 编码缓存模型对应14 维多面锥体的面不等式的正确性。
**English:** This section will complete the certification of the different groups of the different types listed in section 3.3 and explain how the symmmsymmmsymmsymmsymsymsymsymsymness of the index indexes of the documents and user index symmsymsymmetability of the index indexes of the user index indexes, using the demonstrated differences of the different variations from the demonstrated variations to derive the correctness of the corresponding derived differences from the respective different variations of the respective derived species, and thus demonstrate the correctness of all the face differences used to describe the N = 3, K = 2 code-code cache model for 14 dimensions of multi-dimensional polyc polycoric cones.

<a id="H131"></a>
### 1. 公式(3.8) 和(3.9) 的证明：对于i = 1, 2, 3，
**English:** 1. Equation(3.8) 和(3.9) 的Proof：对于i = 1, 2, 3，

<a id="E232"></a>
**Equation E232 · PDF p.69 · low confidence**

**Original source text:** M2 + R(i,1) ≥H(Z2) + H(Xi1) (3.110)

![Original equation E232](assets/equations/E232.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S568"></a>
**Original · PDF p.69:** ≥H(Z2, Xi1)
**English:** ≥H(Z2, Xi1)

<a id="E233"></a>
**Equation E233 · PDF p.69 · low confidence**

**Original source text:** =H(W1, Z2, Xi1) (3.111)

![Original equation E233](assets/equations/E233.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S569"></a>
**Original · PDF p.69:** ≥H(W1)
**English:** ≥H(W1)

<a id="E234"></a>
**Equation E234 · PDF p.69 · low confidence**

**Original source text:** =F1 (3.112)

![Original equation E234](assets/equations/E234.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S570"></a>
**Original · PDF p.69:** 其中(3.110) 由(3.4) 和(3.6) 推出，(3.111) 由(3.7) 推出，(3.112) 由(3.1) 推出。
**English:** of which was launched by and , by , by / by . by . . . . Z. . . . . . . . Z. Z. Z. Z. . Z. Z. Z. Z. Z. Z. Z. Z

<a id="H132"></a>
### 2. 公式(3.10) 的证明:
**English:** 2. Equation(3.10) 的Proof:

<a id="E235"></a>
**Equation E235 · PDF p.69 · low confidence**

**Original source text:** M1 + M2 + R(2,1) ≥H(Z1) + H(Z2) + H(X21) (3.113)

![Original equation E235](assets/equations/E235.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S571"></a>
**Original · PDF p.69:** ≥H(Z1, Z2, X21)
**English:** ≥H(Z1, Z2, X21)

<a id="E236"></a>
**Equation E236 · PDF p.69 · low confidence**

**Original source text:** = H(W1, W2, Z1, Z2, X21) (3.114)

![Original equation E236](assets/equations/E236.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S572"></a>
**Original · PDF p.69:** ≥H(W1, W2)
**English:** ≥H(W1, W2)

<a id="E237"></a>
**Equation E237 · PDF p.69 · low confidence**

**Original source text:** = F1 + F2 (3.115)

![Original equation E237](assets/equations/E237.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E238"></a>
**Equation E238 · PDF p.69 · low confidence**

**Original source text:** 其中(3.113) 由(3.4) 和(3.6) 推出，(3.114) 由(3.7) 推出，而(3.115) 由(3.1) 和(3.2)

![Original equation E238](assets/equations/E238.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S573"></a>
**Original · PDF p.69:** 共同推出。后续的证明将反复使用(3.1)、(3.2)、(3.4)、(3.6) 和(3.7)，方法与此处 类似。为避免重复，后续将不再对这些步骤进行额外说明。
**English:** Joint roll-out. The follow-up certification will be repeated and used in , , , , and , and , similar to here, and will be used repeatedly. To avoid duplication, no additional description of these steps will be provided.

<a id="H133"></a>
### 3. 公式(3.11) 至(3.16) 的证明: 对于i, j = 1, 2, 3，
**English:** 3. Equation(3.11) 至(3.16) 的Proof: 对于i, j = 1, 2, 3，

<a id="S574"></a>
**Original · PDF p.69:** M2 + R(i,1) + R(j,2) ≥H(Z2) + H(Xi1) + H(Xj2)
**English:** M2 + R(i,1) + R(j,2) ≥H(Z2) + H(Xi1) + H(Xj2)

<a id="S575"></a>
**Original · PDF p.69:** ≥H(Z2, Xi1, Xj2) = H(W1, W2, Z2, Xi1, Xj2) ≥H(W1, W2)
**English:** ≥H(Z2, Xi1, Xj2) = H(W1, W2, Z2, Xi1, Xj2) ≥H(W1, W2)

<a id="E239"></a>
**Equation E239 · PDF p.69 · low confidence**

**Original source text:** = F1 + F2 (3.116)

![Original equation E239](assets/equations/E239.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-70"></a>
## PDF page 70

<a id="H134"></a>
### 4. 公式(3.17) 至(3.23) 的证明: 对于i, j, k = 1, 2, 3，
**English:** 4. Equation(3.17) 至(3.23) 的Proof: 对于i, j, k = 1, 2, 3，

<a id="S576"></a>
**Original · PDF p.70:** M2 + R(i,1) + R(j,2) + R(k,3) ≥H(Z2) + H(Xi1) + H(Xj2) + H(Xk3)
**English:** M2 + R(i,1) + R(j,2) + R(k,3) ≥H(Z2) + H(Xi1) + H(Xj2) + H(Xk3)

<a id="S577"></a>
**Original · PDF p.70:** ≥H(Z2, Xi1, Xj2, Xk3) = H(W1, W2, W3, Z2, Xi1, Xj2, Xk3) ≥H(W1, W2, W3) = F1 + F2 + F3
**English:** ≥H(Z2, Xi1, Xj2, Xk3) = H(W1, W2, W3, Z2, Xi1, Xj2, Xk3) ≥H(W1, W2, W3) = F1 + F2 + F3

<a id="H135"></a>
### 5. 公式(3.24) 至(3.25) 的证明: 对于(i, j) = (1, 2), (2, 1), (2, 2)，
**English:** 5. Equation(3.24) 至(3.25) 的Proof: 对于(i, j) = (1, 2), (2, 1), (2, 2)，

<a id="S578"></a>
**Original · PDF p.70:** M1 + M2 + R(1,i) + R(j,1) ≥H(Z1) + H(Z2) + H(X1i) + H(Xj1)
**English:** M1 + M2 + R(1,i) + R(j,1) ≥H(Z1) + H(Z2) + H(X1i) + H(Xj1)

<a id="S579"></a>
**Original · PDF p.70:** ≥H(Z1, X1i) + H(Z2, Xj1) = H(W1, Z1, X1i) + H(W1, Z2, Xj1)
**English:** ≥H(Z1, X1i) + H(Z2, Xj1) = H(W1, Z1, X1i) + H(W1, Z2, Xj1)

<a id="E240"></a>
**Equation E240 · PDF p.70 · low confidence**

**Original source text:** ≥H(W1) + H(Z1, Z2, X1i, Xj1) (3.117)

![Original equation E240](assets/equations/E240.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S580"></a>
**Original · PDF p.70:** = H(W1) + H(W1, W2, Z1, Z2, X1i, Xj1) ≥H(W1) + H(W1, W2) = 2F1 + F2
**English:** = H(W1) + H(W1, W2, Z1, Z2, X1i, Xj1) ≥H(W1) + H(W1, W2) = 2F1 + F2

<a id="S581"></a>
**Original · PDF p.70:** 其中(3.117) 利用了熵函数的子模性质，即H(A) + H(B) ≥H(A ∪B) + H(A ∩B)。 后续证明将反复使用这一性质，为避免重复，后续将不再对这些步骤进行额外说明。
**English:** Of these, uses the submoder-moderative properties of the entropon function, H(A) + H(B) ⁇ H (A ⁇ B) ⁇ H (A ⁇ B) ⁇ H ⁇ H (A ⁇ B) + H (A ⁇ B) + H (A ⁇ B), of which uses the sub-modified properties of the astrylylylylylated, which will be used repeatedly and will not be further described in the follow-up, in order to avoid duplication, in order to avoid duplication. These steps will not be further described.

<a id="H136"></a>
### 6. 公式(3.26) 的证明:
**English:** 6. Equation(3.26) 的Proof:

<a id="S582"></a>
**Original · PDF p.70:** M1 + 2M2 + R(2,1) + R(3,1) ≥H(Z1) + 2H(Z2) + H(X21) + H(X31)
**English:** M1 + 2M2 + R(2,1) + R(3,1) ≥H(Z1) + 2H(Z2) + H(X21) + H(X31)

<a id="S583"></a>
**Original · PDF p.70:** ≥H(Z1, Z2, X21) + H(Z2, X31) = H(W1, W2, Z1, Z2, X21) + H(W1, Z2, X31) ≥H(W1, Z2) + H(W1, W2, Z1, Z2, X21, X31) = H(W1, Z2) + H(W1, W2, W3, Z1, Z2, X21, X31) ≥H(W1) + H(W1, W2, W3) = 2F1 + F2 + F3
**English:** ≥H(Z1, Z2, X21) + H(Z2, X31) = H(W1, W2, Z1, Z2, X21) + H(W1, Z2, X31) ≥H(W1, Z2) + H(W1, W2, Z1, Z2, X21, X31) = H(W1, Z2) + H(W1, W2, W3, Z1, Z2, X21, X31) ≥H(W1) + H(W1, W2, W3) = 2F1 + F2 + F3

<a id="H137"></a>
### 7. 公式(3.27) 的证明:
**English:** 7. Equation(3.27) 的Proof:

<a id="S584"></a>
**Original · PDF p.70:** M1 + M2 + 2R(1,1) + R(3,2) ≥H(Z1) + H(Z2) + 2H(X11) + H(X32)
**English:** M1 + M2 + 2R(1,1) + R(3,2) ≥H(Z1) + H(Z2) + 2H(X11) + H(X32)

<a id="S585"></a>
**Original · PDF p.70:** ≥H(Z1, X11) + H(Z2, X11, X32) = H(W1, Z1, X11) + H(W1, W2, Z2, X11, X32)
**English:** ≥H(Z1, X11) + H(Z2, X11, X32) = H(W1, Z1, X11) + H(W1, W2, Z2, X11, X32)


<a id="pdf-page-71"></a>
## PDF page 71

<a id="H138"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S586"></a>
**Original · PDF p.71:** ≥H(W1, X11) + H(W1, W2, Z1, Z2, X11, X32) = H(W1, X11) + H(W1, W2, W3, Z1, Z2, X11, X32) ≥H(W1) + H(W1, W2, W3) = 2F1 + F2 + F3
**English:** ≥H(W1, X11) + H(W1, W2, Z1, Z2, X11, X32) = H(W1, X11) + H(W1, W2, W3, Z1, Z2, X11, X32) ≥H(W1) + H(W1, W2, W3) = 2F1 + F2 + F3

<a id="H139"></a>
### 8. 公式(3.28) 的证明:
**English:** 8. Equation(3.28) 的Proof:

<a id="S587"></a>
**Original · PDF p.71:** M1 + M2 + R(1,3) + R(2,1) ≥H(Z1) + H(Z2) + H(X13) + H(X21) ≥H(Z1, X13) + H(Z2, X21) =H(W1, Z1, X13) + H(W1, Z2, X21) ≥H(W1) + H(W1, Z1, Z2, X13, X21) =H(W1) + H(W1, W2, W3, Z1, Z2, X13, X21) ≥H(W1) + H(W1, W2, W3) =2F1 + F2 + F3
**English:** M1 + M2 + R(1,3) + R(2,1) ≥H(Z1) + H(Z2) + H(X13) + H(X21) ≥H(Z1, X13) + H(Z2, X21) =H(W1, Z1, X13) + H(W1, Z2, X21) ≥H(W1) + H(W1, Z1, Z2, X13, X21) =H(W1) + H(W1, W2, W3, Z1, Z2, X13, X21) ≥H(W1) + H(W1, W2, W3) =2F1 + F2 + F3

<a id="H140"></a>
### 9. 证明(3.29)-(3.48): 对于a, b, c, d ∈{1, 2, 3}, 其中至少有一个的值为3,
**English:** 9. Proof(3.29)-(3.48): 对于a, b, c, d ∈{1, 2, 3}, 其中至少有一个的值为3,

<a id="S588"></a>
**Original · PDF p.71:** M1 + M2 + R(1,a) + R(2,b) + R(c,1) + R(d,2) ≥H(Z1) + H(Z2) + H(X1a) + H(X2b) + H(Xc1) + H(Xd2) ≥H(Z1, X1a, X2b) + H(Z2, Xc1, Xd2) =H(W1, W2, Z1, X1a, X2b) + H(W1, W2, Z2, Xc1, Xd2) ≥H(W1, W2) + H(W1, W2, Z1, Z2, X1a, X2b, Xc1, Xd2) =H(W1, W2) + H(W1, W2, W3, Z1, Z2, X1a, X2b, Xc1, Xd2) ≥H(W1, W2) + H(W1, W2, W3) =2F1 + 2F2 + F3
**English:** M1 + M2 + R(1,a) + R(2,b) + R(c,1) + R(d,2) ≥H(Z1) + H(Z2) + H(X1a) + H(X2b) + H(Xc1) + H(Xd2) ≥H(Z1, X1a, X2b) + H(Z2, Xc1, Xd2) =H(W1, W2, Z1, X1a, X2b) + H(W1, W2, Z2, Xc1, Xd2) ≥H(W1, W2) + H(W1, W2, Z1, Z2, X1a, X2b, Xc1, Xd2) =H(W1, W2) + H(W1, W2, W3, Z1, Z2, X1a, X2b, Xc1, Xd2) ≥H(W1, W2) + H(W1, W2, W3) =2F1 + 2F2 + F3

<a id="H141"></a>
### 10. 证明(3.49):
**English:** 10. Proof(3.49):

<a id="S589"></a>
**Original · PDF p.71:** M1 + 2M2 + R(1,1) + R(2,1) + R(3,1) ≥H(Z1) + 2H(Z2) + H(X11) + H(X21) + H(X31) ≥H(Z1, X11) + H(Z2, X21) + H(Z2, X31) =H(W1, Z1, X11) + H(W1, Z2, X21) + H(W1, Z2, X31) ≥H(W1, Z1, X11) + H(W1, Z2, X21, X31) + H(W1, Z2) ≥H(W1) + H(W1, Z1, Z2, X11, X21, X31) + H(W1)
**English:** M1 + 2M2 + R(1,1) + R(2,1) + R(3,1) ≥H(Z1) + 2H(Z2) + H(X11) + H(X21) + H(X31) ≥H(Z1, X11) + H(Z2, X21) + H(Z2, X31) =H(W1, Z1, X11) + H(W1, Z2, X21) + H(W1, Z2, X31) ≥H(W1, Z1, X11) + H(W1, Z2, X21, X31) + H(W1, Z2) ≥H(W1) + H(W1, Z1, Z2, X11, X21, X31) + H(W1)


<a id="pdf-page-72"></a>
## PDF page 72

<a id="S590"></a>
**Original · PDF p.72:** =2H(W1) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) ≥2H(W1) + H(W1, W2, W3) =3F1 + F2 + F3
**English:** =2H(W1) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) ≥2H(W1) + H(W1, W2, W3) =3F1 + F2 + F3

<a id="H142"></a>
### 11. 证明公式(3.50)-(3.55): 对于a, b ∈{1, 2, 3}, 这两个变量中至少有一个的值为3, 并
**English:** 11. ProofEquation(3.50)-(3.55): 对于a, b ∈{1, 2, 3}, 这两个变量中至少有一个的值为3, 并

<a id="S591"></a>
**Original · PDF p.72:** 且对于c, d ∈{1, 2}, 这两个变量中至少有一个的值为2,
**English:** and for c, d, d, d ⁇ d ⁇ 1 {1, 2}, at least one of these two variables has a value of 2,2 of 2, 2 of at least one of the two variables, of 2 values, of 2; 2; 2; 2; 2; 2; 2; 2; 2; 2; 2; 2; 2; 2; 2; 2; and for c, d, d ⁇ d ⁇ d ⁇ d ⁇ d ⁇ r{1, 2; 2; 2; 2; at least one of the two variables has a value of 2, 2, 2; 2; 2; 2; 2; 2; 2; 2; 2; 2; 2; 2; 2; and for c, c, d , d ⁇ d ⁇ ⁇ ⁇ 1; 2; at least one of the two variables of at least one of the two of these two variables at 2, 2; 2; 2; 2; 2; 2; 2; 2; 2; 2; 2; 2;

<a id="S592"></a>
**Original · PDF p.72:** M1 + 2M2 + R(a,1) + R(b,2) + R(1,c) + R(d,1) ≥H(Z1) + 2H(Z2) + H(Xa1) + H(Xb2) + H(X1c) + H(Xd1) ≥H(Z2, Xa1, Xb2) + H(Z1, X1c) + H(Z2, Xd1) =H(W1, W2, Z2, Xa1, Xb2) + H(W1, Z1, X1c) + H(W1, Z2, Xd1) ≥H(W1, W2, Z2, Xa1, Xb2) + H(W1, Z1, Z2, X1c, Xd1) + H(W1) =H(W1, W2, Z2, Xa1, Xb2) + H(W1, W2, Z1, Z2, X1c, Xd1) + H(W1) ≥H(W1, W2, Z2) + H(W1, W2, Z1, Z2, Xa1, Xb2, X1c, Xd1) + H(W1) =H(W1, W2, W3, Z1, Z2, Xa1, Xb2, X1c, Xd1) + H(W1) + H(W1, W2, Z2) ≥H(W1, W2) + H(W1, W2, W3) + H(W1) =3F1 + 2F2 + F3
**English:** M1 + 2M2 + R(a,1) + R(b,2) + R(1,c) + R(d,1) ≥H(Z1) + 2H(Z2) + H(Xa1) + H(Xb2) + H(X1c) + H(Xd1) ≥H(Z2, Xa1, Xb2) + H(Z1, X1c) + H(Z2, Xd1) =H(W1, W2, Z2, Xa1, Xb2) + H(W1, Z1, X1c) + H(W1, Z2, Xd1) ≥H(W1, W2, Z2, Xa1, Xb2) + H(W1, Z1, Z2, X1c, Xd1) + H(W1) =H(W1, W2, Z2, Xa1, Xb2) + H(W1, W2, Z1, Z2, X1c, Xd1) + H(W1) ≥H(W1, W2, Z2) + H(W1, W2, Z1, Z2, Xa1, Xb2, X1c, Xd1) + H(W1) =H(W1, W2, W3, Z1, Z2, Xa1, Xb2, X1c, Xd1) + H(W1) + H(W1, W2, Z2) ≥H(W1, W2) + H(W1, W2, W3) + H(W1) =3F1 + 2F2 + F3

<a id="H143"></a>
### 12. 证明(3.56), (3.57) 以及(3.62)-(3.65): 对于a, b ∈{1, 2, 3}，其中至少有一个取值为
**English:** 12. Proof(3.56), (3.57) 以及(3.62)-(3.65): 对于a, b ∈{1, 2, 3}，其中至少有一个取值为

<a id="S593"></a>
**Original · PDF p.72:** 3；对于c, d ∈{1, 2}，其中至少有一个取值为2；对于e ∈{1, 2, 3}
**English:** 3; for c, d ⁇ d ⁇ {1, 2}, at least one of which has a value of 2; for e ⁇ e ⁇ 1, 2, 3 ⁇ , 3 ⁇ , 3 ⁇ , 3 ⁇ c, d ⁇ d ⁇ ⁇ ⁇ ⁇ 1 {1, 2 ⁇ , 2}, at least one of which has a value of 2; for e ⁇ e ⁇ e ⁇ e ⁇ 1 {1,1, 2, 2, 3 ⁇ ; for e ⁇ e {1, 2, 2, 3 ⁇ 3 ⁇ }; for c, d ⁇ d ⁇ {1, 2}, 2}, at least one of which has a value of 2; for e ⁇ e ⁇ e {1,1,1, 2, 2, 2, 3 ⁇ , 3 ⁇ e ⁇ e {1, 2, 2, 2, 3 ⁇ , 3} ; for c, c, d , d ⁇ ⁇ {1,1, 2, 2}, 2}, at least one of which has a value of 2; for e ⁇ {1,1,1,1, 2, 2, 2, 2, 2, 3 ⁇ e {1,1,1, 2, 2, 2,, 2, 3 ⁇ e ⁇ e, e ⁇ e ⁇

<a id="S594"></a>
**Original · PDF p.72:** M1 + 2M2 + R(a,1) + R(b,2) + R(1,c) + R(d,1) + R(e,3) ≥H(Z1) + 2H(Z2) + H(Xa1) + H(Xb2) + H(X1c)
**English:** M1 + 2M2 + R(a,1) + R(b,2) + R(1,c) + R(d,1) + R(e,3) ≥H(Z1) + 2H(Z2) + H(Xa1) + H(Xb2) + H(X1c)

<a id="E241"></a>
**Equation E241 · PDF p.72 · low confidence**

**Original source text:** + H(Xd1) + H(Xe3) (3.118)

![Original equation E241](assets/equations/E241.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S595"></a>
**Original · PDF p.72:** ≥H(Z2, Xa1, Xb2) + H(Z1, X1c) + H(Z2, Xd1) + H(Xe3) =H(W1, W2, Z2, Xa1, Xb2) + H(W1, Z1, X1c) + H(W1, Z2, Xd1) + H(Xe3) ≥H(W1, W2, Z2, Xa1, Xb2) + H(W1, Z1, Z2, X1c, Xd1) + H(W1) + H(Xe3) =H(W1, W2, Z2, Xa1, Xb2) + H(W1, W2, Z1, Z2, X1c, Xd1) + H(W1) + H(Xe3) ≥H(W1, W2, Z2) + H(W1, W2, Z1, Z2, Xa1, Xb2, X1c, Xd1) + H(Xe3) + H(W1)
**English:** ≥H(Z2, Xa1, Xb2) + H(Z1, X1c) + H(Z2, Xd1) + H(Xe3) =H(W1, W2, Z2, Xa1, Xb2) + H(W1, Z1, X1c) + H(W1, Z2, Xd1) + H(Xe3) ≥H(W1, W2, Z2, Xa1, Xb2) + H(W1, Z1, Z2, X1c, Xd1) + H(W1) + H(Xe3) =H(W1, W2, Z2, Xa1, Xb2) + H(W1, W2, Z1, Z2, X1c, Xd1) + H(W1) + H(Xe3) ≥H(W1, W2, Z2) + H(W1, W2, Z1, Z2, Xa1, Xb2, X1c, Xd1) + H(Xe3) + H(W1)


<a id="pdf-page-73"></a>
## PDF page 73

<a id="H144"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S596"></a>
**Original · PDF p.73:** =H(W1, W2, W3, Z1, Z2, Xa1, Xb2, X1c, Xd1) + H(W1, W2, Z2) + H(W1) + H(Xe3) ≥H(W1, W2, W3) + H(W1, W2, Z2, Xe3) + H(W1) =H(W1, W2, W3) + H(W1, W2, W3, Z2, Xe3) + H(W1) ≥H(W1, W2, W3) + H(W1, W2, W3) + H(W1) =3F1 + 2F2 + 2F3
**English:** =H(W1, W2, W3, Z1, Z2, Xa1, Xb2, X1c, Xd1) + H(W1, W2, Z2) + H(W1) + H(Xe3) ≥H(W1, W2, W3) + H(W1, W2, Z2, Xe3) + H(W1) =H(W1, W2, W3) + H(W1, W2, W3, Z2, Xe3) + H(W1) ≥H(W1, W2, W3) + H(W1, W2, W3) + H(W1) =3F1 + 2F2 + 2F3

<a id="H145"></a>
### 13. 证明公式(3.58)-(3.61) 以及(3.66)-(3.70): 对于a, b ∈{1, 2, 3}，其中至少有一个取
**English:** 13. ProofEquation(3.58)-(3.61) 以及(3.66)-(3.70): 对于a, b ∈{1, 2, 3}，其中至少有一个取

<a id="S597"></a>
**Original · PDF p.73:** 值为2；对于c, d ∈{1, 3}，其中至少有一个取值为3；对于e ∈{1, 2, 3}
**English:** Value 2; for c, d ⁇ d ⁇ {1 , 3}, at least one of which has a value of 3; for e ⁇ e ⁇ 1, 2, 3 ⁇ ; for e ⁇ 1, 2, 3 ⁇ ; for c, d ⁇ d ⁇ ⁇ {{1 , 3 ⁇ , 3 ⁇ , 3}, at least one of which has a value of 3; for e ⁇ e ⁇ e ⁇ e ⁇ 1 {1,1, 2, 2, 2, 3 ⁇ 3 ⁇ ; for e ⁇ e ⁇ e {1, 2, 2, 3 ⁇ 3 ⁇ }; for c, d ⁇ d ⁇ {{1 , 3 ⁇ , 3 ⁇ c, d ⁇ c, d ⁇ [1, 3 ⁇ }, 3 ⁇ c, d ⁇ ⁇ {1, 3 ⁇ , 3 ⁇ c, 3 ⁇ , 3; for e ⁇ e {1, 1, 2, 2, 2, 2, 2, 2, 3 ⁇ 3, 3 ⁇ ⁇ , 2 e ⁇ {1, 1, 2, 2, 2, 2, 2, 2, 2, 3 ⁇ 3, 3 ⁇ , 3 ⁇ e ; e ⁇ e ⁇ e ⁇ ⁇ e ⁇ ⁇ {e ⁇ {e ⁇

<a id="S598"></a>
**Original · PDF p.73:** M1 + 2M2 + R(a,1) + R(b,3) + R(1,c) + R(d,1) + R(e,2) ≥H(Z1) + 2H(Z2) + H(Xa1) + H(Xb3) + H(X1c) + H(Xd1) + H(Xe2) ≥H(Z2, Xa1, Xb3) + H(Z1, X1c) + H(Z2, Xd1) + H(Xe2) =H(W1, W3, Z2, Xa1, Xb3) + H(W1, Z1, X1c) + H(W1, Z2, Xd1) + H(Xe2) ≥H(W1, W3, Z2, Xa1, Xb3) + H(W1, Z1, Z2, X1c, Xd1) + H(W1) + H(Xe2) =H(W1, W3, Z2, Xa1, Xb2) + H(W1, W3, Z1, Z2, X1c, Xd1) + H(W1) + H(Xe2) ≥H(W1, W3, Z2) + H(W1, W3, Z1, Z2, Xa1, Xb2, X1c, Xd1) + H(Xe2) + H(W1) =H(W1, W2, W3, Z1, Z2, Xa1, Xb2, X1c, Xd1) + H(W1) + H(W1, W3, Z2) + H(Xe2) ≥H(W1, W2, W3) + H(W1, W3, Z2, Xe2) + H(W1) =H(W1, W2, W3) + H(W1, W2, W3, Z2, Xe2) + H(W1) ≥H(W1, W2, W3) + H(W1, W2, W3) + H(W1) =3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + R(a,1) + R(b,3) + R(1,c) + R(d,1) + R(e,2) ≥H(Z1) + 2H(Z2) + H(Xa1) + H(Xb3) + H(X1c) + H(Xd1) + H(Xe2) ≥H(Z2, Xa1, Xb3) + H(Z1, X1c) + H(Z2, Xd1) + H(Xe2) =H(W1, W3, Z2, Xa1, Xb3) + H(W1, Z1, X1c) + H(W1, Z2, Xd1) + H(Xe2) ≥H(W1, W3, Z2, Xa1, Xb3) + H(W1, Z1, Z2, X1c, Xd1) + H(W1) + H(Xe2) =H(W1, W3, Z2, Xa1, Xb2) + H(W1, W3, Z1, Z2, X1c, Xd1) + H(W1) + H(Xe2) ≥H(W1, W3, Z2) + H(W1, W3, Z1, Z2, Xa1, Xb2, X1c, Xd1) + H(Xe2) + H(W1) =H(W1, W2, W3, Z1, Z2, Xa1, Xb2, X1c, Xd1) + H(W1) + H(W1, W3, Z2) + H(Xe2) ≥H(W1, W2, W3) + H(W1, W3, Z2, Xe2) + H(W1) =H(W1, W2, W3) + H(W1, W2, W3, Z2, Xe2) + H(W1) ≥H(W1, W2, W3) + H(W1, W2, W3) + H(W1) =3F1 + 2F2 + 2F3

<a id="H146"></a>
### 14. 证明(3.71):
**English:** 14. Proof(3.71):

<a id="S599"></a>
**Original · PDF p.73:** 2M1 + 2M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,2) ≥2H(Z1) + 2H(Z2) + 3H(X11) + H(X21) + H(X23) + H(X32)
**English:** 2M1 + 2M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,2) ≥2H(Z1) + 2H(Z2) + 3H(X11) + H(X21) + H(X23) + H(X32)


<a id="pdf-page-74"></a>
## PDF page 74

<a id="S600"></a>
**Original · PDF p.74:** ≥H(Z1, X11, X23) + H(Z1, X11) + H(Z2, X21) + H(Z2, X11, X32) =H(W1, W2, Z1, X11, X23) + H(W1, Z1, X11) + H(W1, Z2, X21) + H(W1, W2, Z2, X11, X32) ≥H(W1, W2, Z1, X11, X23) + H(W1, Z1, Z2, X11, X21) + H(W1) + H(W1, W2, Z2, X11, X32) =H(W1, W2, Z1, X11, X23) + H(W1, W2, Z1, Z2, X11, X21) + H(W1) + H(W1, W2, Z2, X11, X32) ≥H(W1, W2, Z1, Z2, X11, X21, X23) + H(W1, W2, Z1, X11) + H(W1) + H(W1, W2, Z2, X11, X32) ≥H(W1, W2, Z1, Z2, X11, X21, X23) + H(W1, W2, X11) + H(W1, W2, Z1, Z2, X11, X32) + H(W1) =H(W1, W2, W3, Z1, Z2, X11, X21, X23) + H(W1, W2, X11) + H(W1, W2, W3, Z1, Z2, X11, X32) + H(W1) ≥H(W1, W2, W3) + H(W1, W2) + H(W1, W2, W3) + H(W1) =4F1 + 3F2 + 2F3
**English:** ≥H(Z1, X11, X23) + H(Z1, X11) + H(Z2, X21) + H(Z2, X11, X32) =H(W1, W2, Z1, X11, X23) + H(W1, Z1, X11) + H(W1, Z2, X21) + H(W1, W2, Z2, X11, X32) ≥H(W1, W2, Z1, X11, X23) + H(W1, Z1, Z2, X11, X21) + H(W1) + H(W1, W2, Z2, X11, X32) =H(W1, W2, Z1, X11, X23) + H(W1, W2, Z1, Z2, X11, X21) + H(W1) + H(W1, W2, Z2, X11, X32) ≥H(W1, W2, Z1, Z2, X11, X21, X23) + H(W1, W2, Z1, X11) + H(W1) + H(W1, W2, Z2, X11, X32) ≥H(W1, W2, Z1, Z2, X11, X21, X23) + H(W1, W2, X11) + H(W1, W2, Z1, Z2, X11, X32) + H(W1) =H(W1, W2, W3, Z1, Z2, X11, X21, X23) + H(W1, W2, X11) + H(W1, W2, W3, Z1, Z2, X11, X32) + H(W1) ≥H(W1, W2, W3) + H(W1, W2) + H(W1, W2, W3) + H(W1) =4F1 + 3F2 + 2F3

<a id="H147"></a>
### 15. 证明(3.72):
**English:** 15. Proof(3.72):

<a id="S601"></a>
**Original · PDF p.74:** 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(2,1) + R(2,3) + R(3,1) ≥2H(Z1) + 2H(Z2) + 2H(X11) + H(X12) + H(X21) + H(X23) + H(X31) ≥H(Z1, X11, X23) + H(Z1, X11) + H(Z2, X21) + H(Z2, X12, X31) =H(W1, W2, Z1, X11, X23) + H(W1, Z1, X11) + H(W1, Z2, X21) + H(W1, W2, Z2, X12, X31) ≥H(W1, W2, Z1, X11, X23) + H(W1, W2, Z1, Z2, X11, X21) + H(W1) + H(W1, W2, Z2, X12, X31) ≥H(W1, W2, Z1, Z2, X11, X21, X23) + H(W1, W2, Z1, X11) + H(W1) + H(W1, W2, Z2, X12, X31) =H(W1, W2, W3, Z1, Z2, X11, X21, X23) + H(W1, W2, Z1, X11) + H(W1) + H(W1, W2, Z2, X12, X31) ≥H(W1, W2, W3) + H(W1) + H(W1, W2)
**English:** 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(2,1) + R(2,3) + R(3,1) ≥2H(Z1) + 2H(Z2) + 2H(X11) + H(X12) + H(X21) + H(X23) + H(X31) ≥H(Z1, X11, X23) + H(Z1, X11) + H(Z2, X21) + H(Z2, X12, X31) =H(W1, W2, Z1, X11, X23) + H(W1, Z1, X11) + H(W1, Z2, X21) + H(W1, W2, Z2, X12, X31) ≥H(W1, W2, Z1, X11, X23) + H(W1, W2, Z1, Z2, X11, X21) + H(W1) + H(W1, W2, Z2, X12, X31) ≥H(W1, W2, Z1, Z2, X11, X21, X23) + H(W1, W2, Z1, X11) + H(W1) + H(W1, W2, Z2, X12, X31) =H(W1, W2, W3, Z1, Z2, X11, X21, X23) + H(W1, W2, Z1, X11) + H(W1) + H(W1, W2, Z2, X12, X31) ≥H(W1, W2, W3) + H(W1) + H(W1, W2)


<a id="pdf-page-75"></a>
## PDF page 75

<a id="H148"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S602"></a>
**Original · PDF p.75:** + H(W1, W2, Z1, Z2, X11, X12, X31) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X11, X12, X31) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3) =4F1 + 3F2 + 2F3
**English:** + H(W1, W2, Z1, Z2, X11, X12, X31) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X11, X12, X31) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3) =4F1 + 3F2 + 2F3

<a id="H149"></a>
### 16. 证明公式(3.73):
**English:** 16. ProofEquation(3.73):

<a id="S603"></a>
**Original · PDF p.75:** 2M1 + 2M2 + 2R(1,1) + 2R(2,1) + R(2,3) + R(3,2) ≥2H(Z1) + 2H(Z2) + 2H(X11) + 2H(X21) + H(X23) + H(X32) ≥H(Z1, X11, X23) + H(Z1, X11) + H(Z2, X21) + H(Z2, X21, X32) =H(W1, W2, Z1, X11, X23) + H(W1, Z1, X11) + H(W1, Z2, X21) + H(W1, W2, Z2, X21, X32) ≥H(W1, W2, Z1, X11, X23) + H(W1, Z1, Z2, X11, X21) + H(W1) + H(W1, W2, Z2, X21, X32) =H(W1, W2, Z1, X11, X23) + H(W1, W2, Z1, Z2, X11, X21) + H(W1) + H(W1, W2, Z2, X21, X32) ≥H(W1, W2, Z1, Z2, X11, X21, X23) + H(W1, W2, Z1, X11) + H(W1) + H(W1, W2, Z2, X21, X32) =H(W1, W2, W3, Z1, Z2, X11, X21, X23) + H(W1) + H(W1, W2, Z1, X11) + H(W1, W2, Z2, X21, X32) ≥H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, Z1, Z2, X11, X21, X32) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3) =4F1 + 3F2 + 2F3
**English:** 2M1 + 2M2 + 2R(1,1) + 2R(2,1) + R(2,3) + R(3,2) ≥2H(Z1) + 2H(Z2) + 2H(X11) + 2H(X21) + H(X23) + H(X32) ≥H(Z1, X11, X23) + H(Z1, X11) + H(Z2, X21) + H(Z2, X21, X32) =H(W1, W2, Z1, X11, X23) + H(W1, Z1, X11) + H(W1, Z2, X21) + H(W1, W2, Z2, X21, X32) ≥H(W1, W2, Z1, X11, X23) + H(W1, Z1, Z2, X11, X21) + H(W1) + H(W1, W2, Z2, X21, X32) =H(W1, W2, Z1, X11, X23) + H(W1, W2, Z1, Z2, X11, X21) + H(W1) + H(W1, W2, Z2, X21, X32) ≥H(W1, W2, Z1, Z2, X11, X21, X23) + H(W1, W2, Z1, X11) + H(W1) + H(W1, W2, Z2, X21, X32) =H(W1, W2, W3, Z1, Z2, X11, X21, X23) + H(W1) + H(W1, W2, Z1, X11) + H(W1, W2, Z2, X21, X32) ≥H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, Z1, Z2, X11, X21, X32) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3) =4F1 + 3F2 + 2F3

<a id="H150"></a>
### 17. 证明公式(3.74):
**English:** 17. ProofEquation(3.74):

<a id="S604"></a>
**Original · PDF p.75:** 2M1 + 2M2 + 2R(1,1) + 2R(2,1) + R(3,1) + R(3,2)
**English:** 2M1 + 2M2 + 2R(1,1) + 2R(2,1) + R(3,1) + R(3,2)


<a id="pdf-page-76"></a>
## PDF page 76

<a id="S605"></a>
**Original · PDF p.76:** ≥2H(Z1) + 2H(Z2) + 2H(X11) + 2H(X21) + H(X31) + H(X32) ≥H(Z1, X11) + H(Z2, X21) + H(Z1, X21) + H(Z2, X32) + H(X11) + H(X31) =H(W1, Z1, X11) + H(W1, Z2, X21) + H(W2, Z1, X21) + H(W2, Z2, X32) + H(X11) + H(X31) ≥H(W1) + H(W1, Z1, Z2, X11, X21) + H(W2, Z2, X32) + H(W2, Z1, X21) + H(X11) + H(X31) =H(W1) + H(W1, W2, Z1, Z2, X11, X21) + H(W2, Z2, X32) + H(W2, Z1, X21) + H(X11) + H(X31) ≥H(W1) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W2, Z2) + H(W2, Z1, X21) + H(X11) + H(X31) ≥H(W1) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W2, Z2, X31) + H(W2, Z1, X21, X11) =H(W1) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W1, W2, Z2, X31) + H(W1, W2, Z1, X11, X21) ≥H(W1) + H(W1, W2, W3) + H(W1, W2) + H(W1, W2, Z1, Z2, X11, X21, X31) =H(W1) + H(W1, W2, W3) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) =H(W1) + H(W1, W2, W3) + H(W1, W2) + H(W1, W2, W3) =4F1 + 3F2 + 2F3
**English:** ≥2H(Z1) + 2H(Z2) + 2H(X11) + 2H(X21) + H(X31) + H(X32) ≥H(Z1, X11) + H(Z2, X21) + H(Z1, X21) + H(Z2, X32) + H(X11) + H(X31) =H(W1, Z1, X11) + H(W1, Z2, X21) + H(W2, Z1, X21) + H(W2, Z2, X32) + H(X11) + H(X31) ≥H(W1) + H(W1, Z1, Z2, X11, X21) + H(W2, Z2, X32) + H(W2, Z1, X21) + H(X11) + H(X31) =H(W1) + H(W1, W2, Z1, Z2, X11, X21) + H(W2, Z2, X32) + H(W2, Z1, X21) + H(X11) + H(X31) ≥H(W1) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W2, Z2) + H(W2, Z1, X21) + H(X11) + H(X31) ≥H(W1) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W2, Z2, X31) + H(W2, Z1, X21, X11) =H(W1) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W1, W2, Z2, X31) + H(W1, W2, Z1, X11, X21) ≥H(W1) + H(W1, W2, W3) + H(W1, W2) + H(W1, W2, Z1, Z2, X11, X21, X31) =H(W1) + H(W1, W2, W3) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) =H(W1) + H(W1, W2, W3) + H(W1, W2) + H(W1, W2, W3) =4F1 + 3F2 + 2F3

<a id="H151"></a>
### 18. 证明公式(3.75):
**English:** 18. ProofEquation(3.75):

<a id="S606"></a>
**Original · PDF p.76:** 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,2) + R(2,3) + R(3,1) ≥2H(Z1) + 2H(Z2) + 2H(X11) + H(X21) + H(X22) + H(X23) + H(X31) ≥H(Z1, X11, X23) + H(Z1, X11) + H(Z2, X21) + H(Z2, X22, X31) =H(W1, W2, Z1, X11, X23) + H(W1, Z1, X11) + H(W1, Z2, X21) + H(W1, W2, Z2, X22, X31) ≥H(W1, W2, Z1, X11, X23) + H(W1, Z1, Z2, X11, X21)
**English:** 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,2) + R(2,3) + R(3,1) ≥2H(Z1) + 2H(Z2) + 2H(X11) + H(X21) + H(X22) + H(X23) + H(X31) ≥H(Z1, X11, X23) + H(Z1, X11) + H(Z2, X21) + H(Z2, X22, X31) =H(W1, W2, Z1, X11, X23) + H(W1, Z1, X11) + H(W1, Z2, X21) + H(W1, W2, Z2, X22, X31) ≥H(W1, W2, Z1, X11, X23) + H(W1, Z1, Z2, X11, X21)


<a id="pdf-page-77"></a>
## PDF page 77

<a id="H152"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S607"></a>
**Original · PDF p.77:** + H(W1) + H(W1, W2, Z2, X22, X31) =H(W1, W2, Z1, X11, X23) + H(W1, W2, Z1, Z2, X11, X21) + H(W1) + H(W1, W2, Z2, X22, X31) ≥H(W1, W2, Z1, Z2, X11, X21, X23) + H(W1, W2, Z1, X11) + H(W1) + H(W1, W2, Z2, X22, X31) =H(W1, W2, W3, Z1, Z2, X11, X21, X23) + H(W1, W2, Z1, X11) + H(W1) + H(W1, W2, Z2, X22, X31) ≥H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, Z1, Z2, X11, X22, X31) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X11, X22, X31) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3) =4F1 + 3F2 + 2F3
**English:** + H(W1) + H(W1, W2, Z2, X22, X31) =H(W1, W2, Z1, X11, X23) + H(W1, W2, Z1, Z2, X11, X21) + H(W1) + H(W1, W2, Z2, X22, X31) ≥H(W1, W2, Z1, Z2, X11, X21, X23) + H(W1, W2, Z1, X11) + H(W1) + H(W1, W2, Z2, X22, X31) =H(W1, W2, W3, Z1, Z2, X11, X21, X23) + H(W1, W2, Z1, X11) + H(W1) + H(W1, W2, Z2, X22, X31) ≥H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, Z1, Z2, X11, X22, X31) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X11, X22, X31) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3) =4F1 + 3F2 + 2F3

<a id="H153"></a>
### 19. 证明公式(3.76):
**English:** 19. ProofEquation(3.76):

<a id="S608"></a>
**Original · PDF p.77:** 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,2) + R(3,1) + R(3,2) ≥2H(Z1) + 2H(Z2) + 2H(X11) + H(X21) + H(X22) + H(X31) + H(X32) ≥H(Z1, X11) + H(Z2, X21) + H(Z1, X22) + H(Z2, X32) + H(X11) + H(X31) =H(W1, Z1, X11) + H(W1, Z2, X21) + H(W2, Z1, X22) + H(W2, Z2, X32) + H(X11) + H(X31) ≥H(W1) + H(W1, Z1, Z2, X11, X21) + H(W2, Z2, X32) + H(W2, Z1, X22) + H(X11) + H(X31) =H(W1) + H(W1, W2, Z1, Z2, X11, X21) + H(X11) + H(W2, Z2, X32) + H(W2, Z1, X22) + H(X31) ≥H(W1) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W2, Z2) + H(W2, Z1, X22) + H(X11) + H(X31) =H(W1) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W2, Z2) + H(W2, Z1, X22) + H(X11) + H(X31) ≥H(W1) + H(W1, W2, W3) + H(W2, Z2, X31) + H(W2, Z1, X11, X22)
**English:** 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,2) + R(3,1) + R(3,2) ≥2H(Z1) + 2H(Z2) + 2H(X11) + H(X21) + H(X22) + H(X31) + H(X32) ≥H(Z1, X11) + H(Z2, X21) + H(Z1, X22) + H(Z2, X32) + H(X11) + H(X31) =H(W1, Z1, X11) + H(W1, Z2, X21) + H(W2, Z1, X22) + H(W2, Z2, X32) + H(X11) + H(X31) ≥H(W1) + H(W1, Z1, Z2, X11, X21) + H(W2, Z2, X32) + H(W2, Z1, X22) + H(X11) + H(X31) =H(W1) + H(W1, W2, Z1, Z2, X11, X21) + H(X11) + H(W2, Z2, X32) + H(W2, Z1, X22) + H(X31) ≥H(W1) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W2, Z2) + H(W2, Z1, X22) + H(X11) + H(X31) =H(W1) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W2, Z2) + H(W2, Z1, X22) + H(X11) + H(X31) ≥H(W1) + H(W1, W2, W3) + H(W2, Z2, X31) + H(W2, Z1, X11, X22)


<a id="pdf-page-78"></a>
## PDF page 78

<a id="S609"></a>
**Original · PDF p.78:** =H(W1) + H(W1, W2, W3) + H(W1, W2, Z2, X31) + H(W1, W2, Z1, X11, X22) ≥H(W1) + H(W1, W2, W3) + H(W1, W2) + H(W1, W2, Z1, Z2, X11, X22, X31) =H(W1) + H(W1, W2, W3) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X11, X22, X31) =H(W1) + H(W1, W2, W3) + H(W1, W2) + H(W1, W2, W3) =4F1 + 3F2 + 2F3
**English:** =H(W1) + H(W1, W2, W3) + H(W1, W2, Z2, X31) + H(W1, W2, Z1, X11, X22) ≥H(W1) + H(W1, W2, W3) + H(W1, W2) + H(W1, W2, Z1, Z2, X11, X22, X31) =H(W1) + H(W1, W2, W3) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X11, X22, X31) =H(W1) + H(W1, W2, W3) + H(W1, W2) + H(W1, W2, W3) =4F1 + 3F2 + 2F3

<a id="H154"></a>
### 20. 证明公式(3.77):
**English:** 20. ProofEquation(3.77):

<a id="S610"></a>
**Original · PDF p.78:** 2M1 + 2M2 + 2R(1,2) + 2R(2,1) + R(2,3) + R(3,2) ≥2H(Z1) + 2H(Z2) + 2H(X12) + 2H(X21) + H(X23) + H(X32) ≥H(Z1, X12, X23) + H(Z1, X12) + H(Z2, X21) + H(Z2, X21, X32) =H(W1, W2, Z1, X12, X23) + H(W1, Z1, X12) + H(W1, Z2, X21) + H(W1, W2, Z2, X21, X32) ≥H(W1, W2, Z1, X12, X23) + H(W1, Z1, Z2, X12, X21) + H(W1) + H(W1, W2, Z2, X21, X32) =H(W1, W2, Z1, X12, X23) + H(W1, W2, Z1, Z2, X12, X21) + H(W1) + H(W1, W2, Z2, X21, X32) ≥H(W1, W2, Z1, Z2, X12, X21, X23) + H(W1) + H(W1, W2, Z1, X12) + H(W1, W2, Z2, X21, X32) =H(W1, W2, W3, Z1, Z2, X12, X21, X23) + H(W1) + H(W1, W2, Z1, X12) + H(W1, W2, Z2, X21, X32) ≥H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, Z1, Z2, X12, X21, X32) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X12, X21, X32) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3)
**English:** 2M1 + 2M2 + 2R(1,2) + 2R(2,1) + R(2,3) + R(3,2) ≥2H(Z1) + 2H(Z2) + 2H(X12) + 2H(X21) + H(X23) + H(X32) ≥H(Z1, X12, X23) + H(Z1, X12) + H(Z2, X21) + H(Z2, X21, X32) =H(W1, W2, Z1, X12, X23) + H(W1, Z1, X12) + H(W1, Z2, X21) + H(W1, W2, Z2, X21, X32) ≥H(W1, W2, Z1, X12, X23) + H(W1, Z1, Z2, X12, X21) + H(W1) + H(W1, W2, Z2, X21, X32) =H(W1, W2, Z1, X12, X23) + H(W1, W2, Z1, Z2, X12, X21) + H(W1) + H(W1, W2, Z2, X21, X32) ≥H(W1, W2, Z1, Z2, X12, X21, X23) + H(W1) + H(W1, W2, Z1, X12) + H(W1, W2, Z2, X21, X32) =H(W1, W2, W3, Z1, Z2, X12, X21, X23) + H(W1) + H(W1, W2, Z1, X12) + H(W1, W2, Z2, X21, X32) ≥H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, Z1, Z2, X12, X21, X32) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X12, X21, X32) =H(W1, W2, W3) + H(W1) + H(W1, W2) + H(W1, W2, W3)


<a id="pdf-page-79"></a>
## PDF page 79

<a id="H155"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S611"></a>
**Original · PDF p.79:** =4F1 + 3F2 + 2F3
**English:** =4F1 + 3F2 + 2F3

<a id="H156"></a>
### 21. 证明公式(3.78):
**English:** 21. ProofEquation(3.78):

<a id="S612"></a>
**Original · PDF p.79:** 2M1 + 5M2 + R(1,1) + R(1,2) + 2R(2,2) + R(2,3) + 2R(3,1) ≥2H(Z1) + 5H(Z2) + H(X11) + H(X12) + H(X22) + H(X23) + 2H(X31) ≥H(Z2, X22) + H(Z2, X31) + H(Z2, X12) + H(Z1, X22) + H(Z2, X23) + H(Z2, X31) + H(Z1, X11) =H(W2, Z2, X22) + H(W1, Z2, X31) + H(W2, Z2, X12) + H(W2, Z1, X22) + H(W3, Z2, X23) + H(W1, Z2, X31) + H(W1, Z1, X11) ≥H(Z2) + H(W1, W2, Z2, X22, X31) + H(W2) + H(W2, Z1, Z2, X12, X22) + H(W3, Z2, X23) + H(W1, Z1, Z2, X11, X31) + H(W1) =H(W1, W2, Z2, X22, X31) + H(W2) + H(W1, W2, Z1, Z2, X12, X22) + H(W3, Z2, X23) + H(W1, W3, Z1, Z2, X11, X31) + H(W1) + H(Z2) ≥H(W2) + H(Z2) + H(W1) + H(W1, W2, Z2, X22, X31) + H(W1, W2, Z1, Z2, X12, X22) + H(W3, Z2) + H(W1, W3, Z1, Z2, X11, X23, X31) =H(W2) + H(Z2) + H(W1) + H(W1, W2, Z2, X22, X31) + H(W1, W2, Z1, Z2, X12, X22) + H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X11, X23, X31) ≥H(W2) + H(Z2) + H(W1) + H(W1, W2, Z2, X22) + H(W1, W2, Z1, Z2, X12, X22, X31) + H(W3, Z2) + H(W1, W2, W3) =H(W2) + H(Z2) + H(W1) + H(W1, W2, Z2, X22) + H(W1, W2, W3, Z1, Z2, X12, X22, X31) + H(W3, Z2) + H(W1, W2, W3) =H(W2) + H(Z2) + H(W1) + H(W1, W2, Z2, X22) + H(W3, Z2) + 2H(W1, W2, W3) ≥H(W2) + H(Z2) + H(W1) + H(W1, W2, W3, Z2, X22)
**English:** 2M1 + 5M2 + R(1,1) + R(1,2) + 2R(2,2) + R(2,3) + 2R(3,1) ≥2H(Z1) + 5H(Z2) + H(X11) + H(X12) + H(X22) + H(X23) + 2H(X31) ≥H(Z2, X22) + H(Z2, X31) + H(Z2, X12) + H(Z1, X22) + H(Z2, X23) + H(Z2, X31) + H(Z1, X11) =H(W2, Z2, X22) + H(W1, Z2, X31) + H(W2, Z2, X12) + H(W2, Z1, X22) + H(W3, Z2, X23) + H(W1, Z2, X31) + H(W1, Z1, X11) ≥H(Z2) + H(W1, W2, Z2, X22, X31) + H(W2) + H(W2, Z1, Z2, X12, X22) + H(W3, Z2, X23) + H(W1, Z1, Z2, X11, X31) + H(W1) =H(W1, W2, Z2, X22, X31) + H(W2) + H(W1, W2, Z1, Z2, X12, X22) + H(W3, Z2, X23) + H(W1, W3, Z1, Z2, X11, X31) + H(W1) + H(Z2) ≥H(W2) + H(Z2) + H(W1) + H(W1, W2, Z2, X22, X31) + H(W1, W2, Z1, Z2, X12, X22) + H(W3, Z2) + H(W1, W3, Z1, Z2, X11, X23, X31) =H(W2) + H(Z2) + H(W1) + H(W1, W2, Z2, X22, X31) + H(W1, W2, Z1, Z2, X12, X22) + H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X11, X23, X31) ≥H(W2) + H(Z2) + H(W1) + H(W1, W2, Z2, X22) + H(W1, W2, Z1, Z2, X12, X22, X31) + H(W3, Z2) + H(W1, W2, W3) =H(W2) + H(Z2) + H(W1) + H(W1, W2, Z2, X22) + H(W1, W2, W3, Z1, Z2, X12, X22, X31) + H(W3, Z2) + H(W1, W2, W3) =H(W2) + H(Z2) + H(W1) + H(W1, W2, Z2, X22) + H(W3, Z2) + 2H(W1, W2, W3) ≥H(W2) + H(Z2) + H(W1) + H(W1, W2, W3, Z2, X22)


<a id="pdf-page-80"></a>
## PDF page 80

<a id="S613"></a>
**Original · PDF p.80:** + H(Z2) + 2H(W1, W2, W3) =H(W2) + H(W1) + 3H(W1, W2, W3) + 2H(Z2) =4F1 + 4F2 + 3F3 + 2H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + R(1,1) + R(1,2) + 2R(2,2) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3
**English:** + H(Z2) + 2H(W1, W2, W3) =H(W2) + H(W1) + 3H(W1, W2, W3) + 2H(Z2) =4F1 + 4F2 + 3F3 + 2H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + R(1,1) + R(1,2) + 2R(2,2) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3

<a id="H157"></a>
### 22. 证明公式(3.79):
**English:** 22. ProofEquation(3.79):

<a id="S614"></a>
**Original · PDF p.80:** 2M1 + 4M2 + R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥2H(Z1) + 4H(Z2) + H(X11) + H(X13) + 2H(X21) + H(X22) + 2H(X32) ≥H(Z2, X13) + H(Z2, X32) + H(Z1, X22) + H(Z2, X32) + H(Z2, X21) + H(Z1, X11) + H(X21) =H(W3, Z2, X13) + H(W2, Z2, X32) + H(W2, Z1, X22) + H(W2, Z2, X32) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(X21) ≥H(W3, Z2, X13) + H(W2, Z1, Z2, X22, X32) + H(W2) + H(W2, Z2, X32) + H(W1, Z1, Z2, X11, X21) + H(W1) + H(X21) =H(W3, Z2, X13) + H(W2, W3, Z1, Z2, X22, X32) + H(W2) + H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X21) + H(W1) + H(X21) ≥H(W3, Z2) + H(W2, W3, Z1, Z2, X13, X22, X32) + H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W1) + H(W2) + H(X21) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X13, X22, X32) + H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W1) + H(W2) + H(X21) ≥H(W2, W3, Z2) + H(Z2) + 2H(W1, W2, W3) + H(W1) + H(W2) + H(X21) ≥H(W2, W3, Z2, X21) + 2H(W1, W2, W3) + H(W1) + H(W2) + H(Z2)
**English:** 2M1 + 4M2 + R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥2H(Z1) + 4H(Z2) + H(X11) + H(X13) + 2H(X21) + H(X22) + 2H(X32) ≥H(Z2, X13) + H(Z2, X32) + H(Z1, X22) + H(Z2, X32) + H(Z2, X21) + H(Z1, X11) + H(X21) =H(W3, Z2, X13) + H(W2, Z2, X32) + H(W2, Z1, X22) + H(W2, Z2, X32) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(X21) ≥H(W3, Z2, X13) + H(W2, Z1, Z2, X22, X32) + H(W2) + H(W2, Z2, X32) + H(W1, Z1, Z2, X11, X21) + H(W1) + H(X21) =H(W3, Z2, X13) + H(W2, W3, Z1, Z2, X22, X32) + H(W2) + H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X21) + H(W1) + H(X21) ≥H(W3, Z2) + H(W2, W3, Z1, Z2, X13, X22, X32) + H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W1) + H(W2) + H(X21) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X13, X22, X32) + H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W1) + H(W2) + H(X21) ≥H(W2, W3, Z2) + H(Z2) + 2H(W1, W2, W3) + H(W1) + H(W2) + H(X21) ≥H(W2, W3, Z2, X21) + 2H(W1, W2, W3) + H(W1) + H(W2) + H(Z2)


<a id="pdf-page-81"></a>
## PDF page 81

<a id="H158"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S615"></a>
**Original · PDF p.81:** =H(W1, W2, W3, Z2, X21) + 2H(W1, W2, W3) + H(W1) + H(W2) + H(Z2) =3H(W1, W2, W3) + H(W1) + H(W2) + H(Z2) =4F1 + 4F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3
**English:** =H(W1, W2, W3, Z2, X21) + 2H(W1, W2, W3) + H(W1) + H(W2) + H(Z2) =3H(W1, W2, W3) + H(W1) + H(W2) + H(Z2) =4F1 + 4F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3

<a id="H159"></a>
### 23. 证明公式(3.80):
**English:** 23. ProofEquation(3.80):

<a id="S616"></a>
**Original · PDF p.81:** 2M1 + 4M2 + R(1,1) + R(1,3) + R(2,1) + 2R(2,2) + R(3,1) + R(3,2) ≥2H(Z1) + 4H(Z2) + H(X11) + H(X13) + H(X21) + 2H(X22) + H(X31) + H(X32) ≥H(Z2, X13) + H(Z2, X32) + H(Z1, X22) + H(Z2, X31) + H(Z2, X21) + H(Z1, X11) + H(X22) =H(W3, Z2, X13) + H(W2, Z2, X32) + H(W2, Z1, X22) + H(W1, Z2, X31) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(X22) ≥H(W3, Z2, X13) + H(W2, Z1, Z2, X22, X32) + H(W2) + H(W1, Z2, X31) + H(W1, Z1, Z2, X11, X21) + H(W1) + H(X22) =H(W3, Z2, X13) + H(W2, W3, Z1, Z2, X22, X32) + H(W1, Z2, X31) + H(W1, W2, Z1, Z2, X11, X21) + H(W1) + H(W2) + H(X22) ≥H(W3, Z2) + H(W2, W3, Z1, Z2, X13, X22, X32) + H(W1, Z2) + H(W1, W2, Z1, Z2, X11, X21, X31) + H(W1) + H(W2) + H(X22) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X13, X22, X32) + H(W1, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) + H(W1) + H(W2) + H(X22) ≥H(W1, W3, Z2) + H(Z2) + 2H(W1, W2, W3) + H(W1) + H(W2) + H(X22) ≥H(W1, W3, Z2, X22) + 2H(W1, W2, W3)
**English:** 2M1 + 4M2 + R(1,1) + R(1,3) + R(2,1) + 2R(2,2) + R(3,1) + R(3,2) ≥2H(Z1) + 4H(Z2) + H(X11) + H(X13) + H(X21) + 2H(X22) + H(X31) + H(X32) ≥H(Z2, X13) + H(Z2, X32) + H(Z1, X22) + H(Z2, X31) + H(Z2, X21) + H(Z1, X11) + H(X22) =H(W3, Z2, X13) + H(W2, Z2, X32) + H(W2, Z1, X22) + H(W1, Z2, X31) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(X22) ≥H(W3, Z2, X13) + H(W2, Z1, Z2, X22, X32) + H(W2) + H(W1, Z2, X31) + H(W1, Z1, Z2, X11, X21) + H(W1) + H(X22) =H(W3, Z2, X13) + H(W2, W3, Z1, Z2, X22, X32) + H(W1, Z2, X31) + H(W1, W2, Z1, Z2, X11, X21) + H(W1) + H(W2) + H(X22) ≥H(W3, Z2) + H(W2, W3, Z1, Z2, X13, X22, X32) + H(W1, Z2) + H(W1, W2, Z1, Z2, X11, X21, X31) + H(W1) + H(W2) + H(X22) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X13, X22, X32) + H(W1, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) + H(W1) + H(W2) + H(X22) ≥H(W1, W3, Z2) + H(Z2) + 2H(W1, W2, W3) + H(W1) + H(W2) + H(X22) ≥H(W1, W3, Z2, X22) + 2H(W1, W2, W3)


<a id="pdf-page-82"></a>
## PDF page 82

<a id="S617"></a>
**Original · PDF p.82:** + H(W1) + H(W2) + H(Z2) =H(W1, W2, W3, Z2, X22) + 2H(W1, W2, W3) + H(W1) + H(W2) + H(Z2) =3H(W1, W2, W3) + H(W1) + H(W2) + H(Z2) =4F1 + 4F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + R(1,1) + R(1,3) + R(2,1) + 2R(2,2) + R(3,1) + R(3,2) ≥4F1 + 4F2 + 3F3
**English:** + H(W1) + H(W2) + H(Z2) =H(W1, W2, W3, Z2, X22) + 2H(W1, W2, W3) + H(W1) + H(W2) + H(Z2) =3H(W1, W2, W3) + H(W1) + H(W2) + H(Z2) =4F1 + 4F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + R(1,1) + R(1,3) + R(2,1) + 2R(2,2) + R(3,1) + R(3,2) ≥4F1 + 4F2 + 3F3

<a id="H160"></a>
### 24. 证明公式(3.81):
**English:** 24. ProofEquation(3.81):

<a id="S618"></a>
**Original · PDF p.82:** 2M1 + 4M2 + R(1,1) + R(2,1) + 2R(2,2) + R(2,3) + 2R(3,1) ≥2H(Z1) + 4H(Z2) + H(X11) + H(X21) + 2H(X22) + H(X23) + 2H(X31) ≥H(Z2, X23) + H(Z2, X31) + H(Z1, X11) + H(Z2, X31) + H(Z2, X22) + H(Z1, X21) + H(X22) =H(W3, Z2, X23) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(W1, Z2, X31) + H(W2, Z2, X22) + H(W2, Z1, X21) + H(X22) ≥H(W3, Z2, X23) + H(W1, Z1, Z2, X11, X31) + H(W1) + H(W1, Z2, X31) + H(W2, Z1, Z2, X21, X22) + H(W2) + H(X22) =H(W3, Z2, X23) + H(W1, W3, Z1, Z2, X11, X31) + H(W1) + H(W1, Z2, X31) + H(W1, W2, Z1, Z2, X21, X22) + H(W2) + H(X22) ≥H(W3, Z2) + H(W1, W3, Z1, Z2, X11, X31, X23) + H(W1) + H(W1, Z2) + H(W1, W2, Z1, Z2, X21, X22, X31) + H(W2) + H(X22) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X11, X31, X23) + H(W1, W2, W3, Z1, Z2, X21, X22, X31) + H(W1) + H(W1, Z2) + H(W2) + H(X22) ≥2H(W1, W2, W3) + H(W1) + H(W2) + H(W1, W3, Z2) + H(Z2) + H(X22)
**English:** 2M1 + 4M2 + R(1,1) + R(2,1) + 2R(2,2) + R(2,3) + 2R(3,1) ≥2H(Z1) + 4H(Z2) + H(X11) + H(X21) + 2H(X22) + H(X23) + 2H(X31) ≥H(Z2, X23) + H(Z2, X31) + H(Z1, X11) + H(Z2, X31) + H(Z2, X22) + H(Z1, X21) + H(X22) =H(W3, Z2, X23) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(W1, Z2, X31) + H(W2, Z2, X22) + H(W2, Z1, X21) + H(X22) ≥H(W3, Z2, X23) + H(W1, Z1, Z2, X11, X31) + H(W1) + H(W1, Z2, X31) + H(W2, Z1, Z2, X21, X22) + H(W2) + H(X22) =H(W3, Z2, X23) + H(W1, W3, Z1, Z2, X11, X31) + H(W1) + H(W1, Z2, X31) + H(W1, W2, Z1, Z2, X21, X22) + H(W2) + H(X22) ≥H(W3, Z2) + H(W1, W3, Z1, Z2, X11, X31, X23) + H(W1) + H(W1, Z2) + H(W1, W2, Z1, Z2, X21, X22, X31) + H(W2) + H(X22) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X11, X31, X23) + H(W1, W2, W3, Z1, Z2, X21, X22, X31) + H(W1) + H(W1, Z2) + H(W2) + H(X22) ≥2H(W1, W2, W3) + H(W1) + H(W2) + H(W1, W3, Z2) + H(Z2) + H(X22)


<a id="pdf-page-83"></a>
## PDF page 83

<a id="H161"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S619"></a>
**Original · PDF p.83:** ≥2H(W1, W2, W3) + H(W1) + H(W2) + H(W1, W3, Z2, X22) + H(Z2) =2H(W1, W2, W3) + H(W1) + H(W2) + H(W1, W2, W3, Z2, X22) + H(Z2) =3H(W1, W2, W3) + H(W1) + H(W2) + H(Z2) =4F1 + 4F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + R(1,1) + R(2,1) + 2R(2,2) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3
**English:** ≥2H(W1, W2, W3) + H(W1) + H(W2) + H(W1, W3, Z2, X22) + H(Z2) =2H(W1, W2, W3) + H(W1) + H(W2) + H(W1, W2, W3, Z2, X22) + H(Z2) =3H(W1, W2, W3) + H(W1) + H(W2) + H(Z2) =4F1 + 4F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + R(1,1) + R(2,1) + 2R(2,2) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3

<a id="H162"></a>
### 25. 证明公式(3.82):
**English:** 25. ProofEquation(3.82):

<a id="S620"></a>
**Original · PDF p.83:** 2M1 + 4M2 + R(1,2) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥2H(Z1) + 4H(Z2) + H(X12) + H(X13) + 2H(X21) + H(X22) + 2H(X32) ≥H(Z2, X13) + H(Z2, X32) + H(Z1, X22) + H(Z2, X32) + H(Z2, X21) + H(Z1, X12) + H(X21) =H(W3, Z2, X13) + H(W2, Z2, X32) + H(W2, Z1, X22) + H(W2, Z2, X32) + H(W1, Z2, X21) + H(W1, Z1, X12) + H(X21) ≥H(W3, Z2, X13) + H(W2, Z1, Z2, X22, X32) + H(W2) + H(W2, Z2, X32) + H(W1, Z1, Z2, X12, X21) + H(W1) + H(X21) =H(W3, Z2, X13) + H(W2, W3, Z1, Z2, X22, X32) + H(W2) + H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X12, X21) + H(W1) + H(X21) ≥H(W3, Z2) + H(W2, W3, Z1, Z2, X13, X22, X32) + H(W2, Z2) + H(W1, W2, Z1, Z2, X12, X21, X32) + H(W2) + H(W1) + H(X21) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X13, X22, X32) + H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X12, X21, X32) + H(W2) + H(W1) + H(X21) ≥2H(W1, W2, W3) + H(W2) + H(W1) + H(W2, W3, Z2)
**English:** 2M1 + 4M2 + R(1,2) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥2H(Z1) + 4H(Z2) + H(X12) + H(X13) + 2H(X21) + H(X22) + 2H(X32) ≥H(Z2, X13) + H(Z2, X32) + H(Z1, X22) + H(Z2, X32) + H(Z2, X21) + H(Z1, X12) + H(X21) =H(W3, Z2, X13) + H(W2, Z2, X32) + H(W2, Z1, X22) + H(W2, Z2, X32) + H(W1, Z2, X21) + H(W1, Z1, X12) + H(X21) ≥H(W3, Z2, X13) + H(W2, Z1, Z2, X22, X32) + H(W2) + H(W2, Z2, X32) + H(W1, Z1, Z2, X12, X21) + H(W1) + H(X21) =H(W3, Z2, X13) + H(W2, W3, Z1, Z2, X22, X32) + H(W2) + H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X12, X21) + H(W1) + H(X21) ≥H(W3, Z2) + H(W2, W3, Z1, Z2, X13, X22, X32) + H(W2, Z2) + H(W1, W2, Z1, Z2, X12, X21, X32) + H(W2) + H(W1) + H(X21) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X13, X22, X32) + H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X12, X21, X32) + H(W2) + H(W1) + H(X21) ≥2H(W1, W2, W3) + H(W2) + H(W1) + H(W2, W3, Z2)


<a id="pdf-page-84"></a>
## PDF page 84

<a id="S621"></a>
**Original · PDF p.84:** + H(Z2) + H(X21) ≥2H(W1, W2, W3) + H(W2) + H(W1) + H(W2, W3, Z2, X21) + H(Z2) =2H(W1, W2, W3) + H(W2) + H(W1) + H(W1, W2, W3, Z2, X21) + H(Z2) =3H(W1, W2, W3) + H(W2) + H(W1) + H(Z2) =4F1 + 4F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3
**English:** + H(Z2) + H(X21) ≥2H(W1, W2, W3) + H(W2) + H(W1) + H(W2, W3, Z2, X21) + H(Z2) =2H(W1, W2, W3) + H(W2) + H(W1) + H(W1, W2, W3, Z2, X21) + H(Z2) =3H(W1, W2, W3) + H(W2) + H(W1) + H(Z2) =4F1 + 4F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3

<a id="H163"></a>
### 26. 证明公式(3.83):
**English:** 26. ProofEquation(3.83):

<a id="S622"></a>
**Original · PDF p.84:** 2M1 + 3M2 + 2R(1,1) + 2R(2,1) + R(3,1) + R(3,2) ≥2H(Z1) + 3H(Z2) + 2H(X11) + 2H(X21) + H(X31) + H(X32) ≥H(Z2, X21) + H(Z2, X31) + H(Z1, X11) + H(Z2, X21) + H(Z1, X11) + H(X32) =H(W1, Z2, X21) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(X32) ≥H(W1, Z2, X21) + H(W1, Z1, Z2, X11, X31) + H(W1) + H(W1, Z1, Z2, X11, X21) + H(W1) + H(X32) =H(W1, Z2, X21) + H(W1, W3, Z1, Z2, X11, X31) + H(W1, W2, Z1, Z2, X11, X21) + 2H(W1) + H(X32) ≥H(W1, W3, Z1, Z2, X11, X21, X31) + H(W1, Z2) + H(W1, W2, Z1, Z2, X11, X21) + H(X32) + 2H(W1) =H(W1, W2, W3, Z1, Z2, X11, X21, X31) + H(W1, Z2) + H(W1, W2, Z1, Z2, X11, X21) + H(X32) + 2H(W1) ≥H(W1, W2, W3) + H(W1, W2, Z1, Z2, X11, X21) + H(W1, Z2, X32) + 2H(W1) =H(W1, W2, W3) + H(W1, W2, Z1, Z2, X11, X21) + H(W1, W2, Z2, X32) + 2H(W1) ≥H(W1, W2, Z1, Z2, X11, X21, X32) + H(W1, W2, Z2)
**English:** 2M1 + 3M2 + 2R(1,1) + 2R(2,1) + R(3,1) + R(3,2) ≥2H(Z1) + 3H(Z2) + 2H(X11) + 2H(X21) + H(X31) + H(X32) ≥H(Z2, X21) + H(Z2, X31) + H(Z1, X11) + H(Z2, X21) + H(Z1, X11) + H(X32) =H(W1, Z2, X21) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(X32) ≥H(W1, Z2, X21) + H(W1, Z1, Z2, X11, X31) + H(W1) + H(W1, Z1, Z2, X11, X21) + H(W1) + H(X32) =H(W1, Z2, X21) + H(W1, W3, Z1, Z2, X11, X31) + H(W1, W2, Z1, Z2, X11, X21) + 2H(W1) + H(X32) ≥H(W1, W3, Z1, Z2, X11, X21, X31) + H(W1, Z2) + H(W1, W2, Z1, Z2, X11, X21) + H(X32) + 2H(W1) =H(W1, W2, W3, Z1, Z2, X11, X21, X31) + H(W1, Z2) + H(W1, W2, Z1, Z2, X11, X21) + H(X32) + 2H(W1) ≥H(W1, W2, W3) + H(W1, W2, Z1, Z2, X11, X21) + H(W1, Z2, X32) + 2H(W1) =H(W1, W2, W3) + H(W1, W2, Z1, Z2, X11, X21) + H(W1, W2, Z2, X32) + 2H(W1) ≥H(W1, W2, Z1, Z2, X11, X21, X32) + H(W1, W2, Z2)


<a id="pdf-page-85"></a>
## PDF page 85

<a id="H164"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S623"></a>
**Original · PDF p.85:** + 2H(W1) + H(W1, W2, W3) =H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W1, W2, Z2) + 2H(W1) + H(W1, W2, W3) =H(W1, W2, W3, Z1, Z2, X11, X21, X32) + 2H(W1) + H(W1, W2, Z2) + H(W1, W2, W3) ≥H(W1, W2, W3, Z1, Z2, X11, X21, X32) + 2H(W1) + H(W1, W2) + H(W1, W2, W3, Z2) =2H(W1, W2, W3) + H(W1, W2) + 2H(W1) =5F1 + 3F2 + 2F3
**English:** + 2H(W1) + H(W1, W2, W3) =H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W1, W2, Z2) + 2H(W1) + H(W1, W2, W3) =H(W1, W2, W3, Z1, Z2, X11, X21, X32) + 2H(W1) + H(W1, W2, Z2) + H(W1, W2, W3) ≥H(W1, W2, W3, Z1, Z2, X11, X21, X32) + 2H(W1) + H(W1, W2) + H(W1, W2, W3, Z2) =2H(W1, W2, W3) + H(W1, W2) + 2H(W1) =5F1 + 3F2 + 2F3

<a id="H165"></a>
### 27. 证明公式(3.84):
**English:** 27. ProofEquation(3.84):

<a id="S624"></a>
**Original · PDF p.85:** 2M1 + 4M2 + 3R(1,1) + R(1,2) + R(1,3) + R(2,3) + R(3,2) ≥2H(Z1) + 4H(Z2) + 3H(X11) + H(X12) + H(X13) + H(X23) + H(X32) ≥H(Z2, X23) + H(Z2, X11) + H(Z1, X13) + H(Z2, X32) + H(Z2, X11) + H(Z1, X12) + H(X11) =H(W3, Z2, X23) + H(W1, Z2, X11) + H(W1, Z1, X13) + H(W2, Z2, X32) + H(W1, Z2, X11) + H(W1, Z1, X12) + H(X11) ≥H(W3, Z2, X23) + H(W1, Z1, Z2, X11, X13) + H(W1) + H(W2, Z2, X32) + H(W1, Z1, Z2, X11, X12) + H(W1) + H(X11) =H(W3, Z2, X23) + H(W1, W3, Z1, Z2, X11, X13) + H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X12) + H(X11) + 2H(W1) ≥H(W3, Z2) + H(W1, W3, Z1, Z2, X11, X13, X23) + H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X12, X32) + H(X11) + 2H(W1) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X11, X13, X23) + H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X12, X32) + H(X11) + 2H(W1) ≥2H(W1, W2, W3) + 2H(W1) + H(Z2) + H(W2, W3, Z2)
**English:** 2M1 + 4M2 + 3R(1,1) + R(1,2) + R(1,3) + R(2,3) + R(3,2) ≥2H(Z1) + 4H(Z2) + 3H(X11) + H(X12) + H(X13) + H(X23) + H(X32) ≥H(Z2, X23) + H(Z2, X11) + H(Z1, X13) + H(Z2, X32) + H(Z2, X11) + H(Z1, X12) + H(X11) =H(W3, Z2, X23) + H(W1, Z2, X11) + H(W1, Z1, X13) + H(W2, Z2, X32) + H(W1, Z2, X11) + H(W1, Z1, X12) + H(X11) ≥H(W3, Z2, X23) + H(W1, Z1, Z2, X11, X13) + H(W1) + H(W2, Z2, X32) + H(W1, Z1, Z2, X11, X12) + H(W1) + H(X11) =H(W3, Z2, X23) + H(W1, W3, Z1, Z2, X11, X13) + H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X12) + H(X11) + 2H(W1) ≥H(W3, Z2) + H(W1, W3, Z1, Z2, X11, X13, X23) + H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X12, X32) + H(X11) + 2H(W1) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X11, X13, X23) + H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X12, X32) + H(X11) + 2H(W1) ≥2H(W1, W2, W3) + 2H(W1) + H(Z2) + H(W2, W3, Z2)


<a id="pdf-page-86"></a>
## PDF page 86

<a id="S625"></a>
**Original · PDF p.86:** + H(X11) ≥2H(W1, W2, W3) + 2H(W1) + H(W2, W3, Z2, X11) + H(Z2) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2, W3, Z2, X11) + H(Z2) =3H(W1, W2, W3) + 2H(W1) + H(Z2) =5F1 + 3F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + 3R(1,1) + R(1,2) + R(1,3) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3
**English:** + H(X11) ≥2H(W1, W2, W3) + 2H(W1) + H(W2, W3, Z2, X11) + H(Z2) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2, W3, Z2, X11) + H(Z2) =3H(W1, W2, W3) + 2H(W1) + H(Z2) =5F1 + 3F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + 3R(1,1) + R(1,2) + R(1,3) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3

<a id="H166"></a>
### 28. 证明公式(3.85):
**English:** 28. ProofEquation(3.85):

<a id="S626"></a>
**Original · PDF p.86:** 2M1 + 4M2 + 3R(1,1) + R(1,3) + R(2,1) + R(2,3) + R(3,2) ≥2H(Z1) + 4H(Z2) + 3H(X11) + H(X13) + H(X21) + H(X23) + H(X32) ≥H(Z2, X11, X32) + H(Z2, X21) + H(Z1, X11) + H(Z2, X23) + H(Z2, X11) + H(Z1, X13) =H(W1, W2, Z2, X11, X32) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(W3, Z2, X23) + H(W1, Z2, X11) + H(W1, Z1, X13) ≥H(W1, W2, Z2, X11, X32) + H(W1, Z1, Z2, X11, X21) + H(W3, Z2, X23) + H(W1, Z1, Z2, X11, X13) + 2H(W1) =H(W1, W2, Z2, X11, X32) + H(W1, W2, Z1, Z2, X11, X21) + H(W3, Z2, X23) + H(W1, W3, Z1, Z2, X11, X13) + 2H(W1) ≥H(W1, W2, Z2, X11) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W3, Z2) + H(W1, W3, Z1, Z2, X11, X13, X23) + 2H(W1) =H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X11, X13, X23) + H(W1, W2, Z2, X11) + 2H(W1) ≥2H(W1, W2, W3) + 2H(W1) + H(W1, W2, W3, Z2, X11) + H(Z2) =3H(W1, W2, W3) + 2H(W1) + H(Z2)
**English:** 2M1 + 4M2 + 3R(1,1) + R(1,3) + R(2,1) + R(2,3) + R(3,2) ≥2H(Z1) + 4H(Z2) + 3H(X11) + H(X13) + H(X21) + H(X23) + H(X32) ≥H(Z2, X11, X32) + H(Z2, X21) + H(Z1, X11) + H(Z2, X23) + H(Z2, X11) + H(Z1, X13) =H(W1, W2, Z2, X11, X32) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(W3, Z2, X23) + H(W1, Z2, X11) + H(W1, Z1, X13) ≥H(W1, W2, Z2, X11, X32) + H(W1, Z1, Z2, X11, X21) + H(W3, Z2, X23) + H(W1, Z1, Z2, X11, X13) + 2H(W1) =H(W1, W2, Z2, X11, X32) + H(W1, W2, Z1, Z2, X11, X21) + H(W3, Z2, X23) + H(W1, W3, Z1, Z2, X11, X13) + 2H(W1) ≥H(W1, W2, Z2, X11) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W3, Z2) + H(W1, W3, Z1, Z2, X11, X13, X23) + 2H(W1) =H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X11, X13, X23) + H(W1, W2, Z2, X11) + 2H(W1) ≥2H(W1, W2, W3) + 2H(W1) + H(W1, W2, W3, Z2, X11) + H(Z2) =3H(W1, W2, W3) + 2H(W1) + H(Z2)


<a id="pdf-page-87"></a>
## PDF page 87

<a id="H167"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S627"></a>
**Original · PDF p.87:** =5F1 + 3F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + 3R(1,1) + R(1,3) + R(2,1) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3
**English:** =5F1 + 3F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + 3R(1,1) + R(1,3) + R(2,1) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3

<a id="H168"></a>
### 29. 证明公式(3.86):
**English:** 29. ProofEquation(3.86):

<a id="S628"></a>
**Original · PDF p.87:** 2M1 + 4M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥2H(Z1) + 4H(Z2) + 3H(X11) + H(X21) + H(X23) + H(X31) + H(X32) ≥H(Z2, X23) + H(Z2, X31) + H(Z1, X11) + H(Z2, X32) + H(Z2, X21) + H(Z1, X11) + H(X11) =H(W3, Z2, X23) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(W2, Z2, X32) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(X11) ≥H(W3, Z2, X23) + H(W1, Z1, Z2, X11, X31) + H(W2, Z2, X32) + H(W1, Z1, Z2, X11, X21) + H(X11) + 2H(W1) =H(W3, Z2, X23) + H(W1, W3, Z1, Z2, X11, X31) + H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X21) + H(X11) + 2H(W1) ≥H(W3, Z2) + H(W1, W3, Z1, Z2, X11, X23, X31) + H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(X11) + 2H(W1) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X11, X23, X31) + H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(X11) + 2H(W1) ≥2H(W1, W2, W3) + 2H(W1) + H(Z2) + H(W2, W3, Z2) + H(X11) ≥2H(W1, W2, W3) + 2H(W1) + H(W2, W3, Z2, X11) + H(Z2) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2, W3, Z2, X11) + H(Z2) =3H(W1, W2, W3) + 2H(W1) + H(Z2) =5F1 + 3F2 + 3F3 + H(Z2)
**English:** 2M1 + 4M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥2H(Z1) + 4H(Z2) + 3H(X11) + H(X21) + H(X23) + H(X31) + H(X32) ≥H(Z2, X23) + H(Z2, X31) + H(Z1, X11) + H(Z2, X32) + H(Z2, X21) + H(Z1, X11) + H(X11) =H(W3, Z2, X23) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(W2, Z2, X32) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(X11) ≥H(W3, Z2, X23) + H(W1, Z1, Z2, X11, X31) + H(W2, Z2, X32) + H(W1, Z1, Z2, X11, X21) + H(X11) + 2H(W1) =H(W3, Z2, X23) + H(W1, W3, Z1, Z2, X11, X31) + H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X21) + H(X11) + 2H(W1) ≥H(W3, Z2) + H(W1, W3, Z1, Z2, X11, X23, X31) + H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(X11) + 2H(W1) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X11, X23, X31) + H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(X11) + 2H(W1) ≥2H(W1, W2, W3) + 2H(W1) + H(Z2) + H(W2, W3, Z2) + H(X11) ≥2H(W1, W2, W3) + 2H(W1) + H(W2, W3, Z2, X11) + H(Z2) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2, W3, Z2, X11) + H(Z2) =3H(W1, W2, W3) + 2H(W1) + H(Z2) =5F1 + 3F2 + 3F3 + H(Z2)


<a id="pdf-page-88"></a>
## PDF page 88

<a id="S629"></a>
**Original · PDF p.88:** 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3
**English:** 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3

<a id="H169"></a>
### 30. 证明公式(3.87):
**English:** 30. ProofEquation(3.87):

<a id="S630"></a>
**Original · PDF p.88:** 2M1 + 4M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(3,1) + R(3,2) ≥2H(Z1) + 4H(Z2) + 2H(X11) + H(X13) + 2H(X21) + H(X31) + H(X32) ≥H(Z2, X32) + H(Z2, X21) + H(Z1, X11) + H(Z2, X31) + H(Z2, X13, X21) + H(Z1, X11) =H(W2, Z2, X32) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(W1, Z2, X31) + H(W1, W3, Z2, X13, X21) + H(W1, Z1, X11) ≥H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X21) + H(W1, W3, Z2, X13, X21) + H(W1, Z1, Z2, X11, X31) + 2H(W1) =H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X21) + H(W1, W3, Z2, X13, X21) + H(W1, W3, Z1, Z2, X11, X31) + 2H(W1) ≥H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W1, W3, Z2) + H(W1, W3, Z1, Z2, X11, X13, X21, X31) + 2H(W1) =H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W1, W3, Z2) + 2H(W1) + H(W1, W2, W3, Z1, Z2, X11, X13, X21, X31) ≥2H(W1, W2, W3) + 2H(W1) + H(Z2) + H(W1, W2, W3, Z2) =3H(W1, W2, W3) + 2H(W1) + H(Z2) =5F1 + 3F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3
**English:** 2M1 + 4M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(3,1) + R(3,2) ≥2H(Z1) + 4H(Z2) + 2H(X11) + H(X13) + 2H(X21) + H(X31) + H(X32) ≥H(Z2, X32) + H(Z2, X21) + H(Z1, X11) + H(Z2, X31) + H(Z2, X13, X21) + H(Z1, X11) =H(W2, Z2, X32) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(W1, Z2, X31) + H(W1, W3, Z2, X13, X21) + H(W1, Z1, X11) ≥H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X21) + H(W1, W3, Z2, X13, X21) + H(W1, Z1, Z2, X11, X31) + 2H(W1) =H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X21) + H(W1, W3, Z2, X13, X21) + H(W1, W3, Z1, Z2, X11, X31) + 2H(W1) ≥H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W1, W3, Z2) + H(W1, W3, Z1, Z2, X11, X13, X21, X31) + 2H(W1) =H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W1, W3, Z2) + 2H(W1) + H(W1, W2, W3, Z1, Z2, X11, X13, X21, X31) ≥2H(W1, W2, W3) + 2H(W1) + H(Z2) + H(W1, W2, W3, Z2) =3H(W1, W2, W3) + 2H(W1) + H(Z2) =5F1 + 3F2 + 3F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 2M1 + 3M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3

<a id="H170"></a>
### 31. 证明公式(3.88):
**English:** 31. ProofEquation(3.88):

<a id="S631"></a>
**Original · PDF p.88:** 2M1 + 3M2 + 2R(1,1) + R(2,1) + R(2,2) + R(2,3) + 2R(3,1) ≥2H(Z1) + 3H(Z2) + 2H(X11) + H(X21) + H(X22)
**English:** 2M1 + 3M2 + 2R(1,1) + R(2,1) + R(2,2) + R(2,3) + 2R(3,1) ≥2H(Z1) + 3H(Z2) + 2H(X11) + H(X21) + H(X22)


<a id="pdf-page-89"></a>
## PDF page 89

<a id="H171"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S632"></a>
**Original · PDF p.89:** + H(X23) + 2H(X31) ≥H(Z2, X21) + H(Z2, X31) + H(Z1, X11) + H(Z2, X31) + H(Z1, X11) + H(X22) + H(X23) =H(W1, Z2, X21) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(X22) + H(X23) ≥H(W1, Z2) + H(W1, Z2, X21, X31) + H(W1, Z1, X11) + H(W1) + H(W1, Z1, Z2, X11, X31) + H(X22) + H(X23) =H(W1, Z2) + H(W1, Z2, X21, X31) + H(W1, Z1, X11) + H(W1) + H(W1, W3, Z1, Z2, X11, X31) + H(X22) + H(X23) ≥H(W1, Z2) + H(W1, Z1, Z2, X11, X21, X31) + H(W1) + H(W1) + H(W1, W3, Z1, Z2, X11, X31) + H(X22) + H(X23) =H(W1, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) + 2H(W1) + H(W1, W3, Z1, Z2, X11, X31) + H(X22) + H(X23) ≥H(W1, W2, W3) + 2H(W1) + H(W1, W3, Z1, Z2, X11, X31) + H(W1, Z2, X23) + H(X22) =H(W1, W2, W3) + 2H(W1) + H(W1, W3, Z1, Z2, X11, X31) + H(W1, W3, Z2, X23) + H(X22) ≥H(W1, W2, W3) + 2H(W1) + H(W1, W3, Z1, Z2, X11, X23, X31) + H(W1, W3, Z2) + H(X22) =H(W1, W2, W3) + 2H(W1) + H(W1, W3, Z2) + H(X22) + H(W1, W2, W3, Z1, Z2, X11, X23, X31) ≥2H(W1, W2, W3) + 2H(W1) + H(W1, W3, Z2, X22) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2, W3, Z2, X22) =3H(W1, W2, W3) + 2H(W1) ≥5F1 + 3F2 + 3F3
**English:** + H(X23) + 2H(X31) ≥H(Z2, X21) + H(Z2, X31) + H(Z1, X11) + H(Z2, X31) + H(Z1, X11) + H(X22) + H(X23) =H(W1, Z2, X21) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(X22) + H(X23) ≥H(W1, Z2) + H(W1, Z2, X21, X31) + H(W1, Z1, X11) + H(W1) + H(W1, Z1, Z2, X11, X31) + H(X22) + H(X23) =H(W1, Z2) + H(W1, Z2, X21, X31) + H(W1, Z1, X11) + H(W1) + H(W1, W3, Z1, Z2, X11, X31) + H(X22) + H(X23) ≥H(W1, Z2) + H(W1, Z1, Z2, X11, X21, X31) + H(W1) + H(W1) + H(W1, W3, Z1, Z2, X11, X31) + H(X22) + H(X23) =H(W1, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) + 2H(W1) + H(W1, W3, Z1, Z2, X11, X31) + H(X22) + H(X23) ≥H(W1, W2, W3) + 2H(W1) + H(W1, W3, Z1, Z2, X11, X31) + H(W1, Z2, X23) + H(X22) =H(W1, W2, W3) + 2H(W1) + H(W1, W3, Z1, Z2, X11, X31) + H(W1, W3, Z2, X23) + H(X22) ≥H(W1, W2, W3) + 2H(W1) + H(W1, W3, Z1, Z2, X11, X23, X31) + H(W1, W3, Z2) + H(X22) =H(W1, W2, W3) + 2H(W1) + H(W1, W3, Z2) + H(X22) + H(W1, W2, W3, Z1, Z2, X11, X23, X31) ≥2H(W1, W2, W3) + 2H(W1) + H(W1, W3, Z2, X22) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2, W3, Z2, X22) =3H(W1, W2, W3) + 2H(W1) ≥5F1 + 3F2 + 3F3

<a id="H172"></a>
### 32. 证明公式(3.89):
**English:** 32. ProofEquation(3.89):

<a id="S633"></a>
**Original · PDF p.89:** 3M1 + 3M2 + 3R(1,1) + 2R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥3H(Z1) + 3H(Z2) + 3H(X11) + 2H(X21) + H(X23) + H(X31) + H(X32) ≥H(Z2, X21) + H(Z1, X11) + H(Z1, X23) + H(Z2, X21) + H(Z2, X31) + H(Z1, X11) + H(X11) + H(X32)
**English:** 3M1 + 3M2 + 3R(1,1) + 2R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥3H(Z1) + 3H(Z2) + 3H(X11) + 2H(X21) + H(X23) + H(X31) + H(X32) ≥H(Z2, X21) + H(Z1, X11) + H(Z1, X23) + H(Z2, X21) + H(Z2, X31) + H(Z1, X11) + H(X11) + H(X32)


<a id="pdf-page-90"></a>
## PDF page 90

<a id="S634"></a>
**Original · PDF p.90:** =H(W1, Z2, X21) + H(W1, Z1, X11) + H(W2, Z1, X23) + H(W1, Z2, X21) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(X11) + H(X32) ≥H(W1) + H(W1, Z1, Z2, X11, X21) + H(W2, Z1, X23) + H(W1, Z2, X21) + H(W1, Z1, Z2, X11, X31) + H(W1) + H(X11) + H(X32) =H(W1, W2, Z1, Z2, X11, X21) + H(W2, Z1, X23) + H(W1, Z2, X21) + H(W1, W3, Z1, Z2, X11, X31) + H(X11) + H(X32) + 2H(W1) ≥H(W2, Z1) + H(W1, W2, Z1, Z2, X11, X21, X23) + H(W1, Z2) + H(W1, W3, Z1, Z2, X11, X21, X31) + H(X11) + H(X32) + 2H(W1) =H(W2, Z1) + H(W1, W2, W3, Z1, Z2, X11, X21, X23) + H(W1, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) + H(X11) + H(X32) + 2H(W1) ≥2H(W1, W2, W3) + 2H(W1) + H(W1, Z2, X32) + H(W2, Z1, X11) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2, Z2, X32) + H(W1, W2, Z1, X11) ≥2H(W1, W2, W3) + 2H(W1) + H(W1, W2) + H(W1, W2, Z1, Z2, X11, X32) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X11, X32) =3H(W1, W2, W3) + 2H(W1) + H(W1, W2) =6F1 + 4F2 + 3F3
**English:** =H(W1, Z2, X21) + H(W1, Z1, X11) + H(W2, Z1, X23) + H(W1, Z2, X21) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(X11) + H(X32) ≥H(W1) + H(W1, Z1, Z2, X11, X21) + H(W2, Z1, X23) + H(W1, Z2, X21) + H(W1, Z1, Z2, X11, X31) + H(W1) + H(X11) + H(X32) =H(W1, W2, Z1, Z2, X11, X21) + H(W2, Z1, X23) + H(W1, Z2, X21) + H(W1, W3, Z1, Z2, X11, X31) + H(X11) + H(X32) + 2H(W1) ≥H(W2, Z1) + H(W1, W2, Z1, Z2, X11, X21, X23) + H(W1, Z2) + H(W1, W3, Z1, Z2, X11, X21, X31) + H(X11) + H(X32) + 2H(W1) =H(W2, Z1) + H(W1, W2, W3, Z1, Z2, X11, X21, X23) + H(W1, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) + H(X11) + H(X32) + 2H(W1) ≥2H(W1, W2, W3) + 2H(W1) + H(W1, Z2, X32) + H(W2, Z1, X11) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2, Z2, X32) + H(W1, W2, Z1, X11) ≥2H(W1, W2, W3) + 2H(W1) + H(W1, W2) + H(W1, W2, Z1, Z2, X11, X32) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2) + H(W1, W2, W3, Z1, Z2, X11, X32) =3H(W1, W2, W3) + 2H(W1) + H(W1, W2) =6F1 + 4F2 + 3F3

<a id="H173"></a>
### 33. 证明公式(3.90):
**English:** 33. ProofEquation(3.90):

<a id="S635"></a>
**Original · PDF p.90:** 3M1 + 5M2 + 3R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + 2R(3,2) ≥2(2H(Z2) + H(X32) + H(X11) + H(Z1) + H(X12)) + H(Z1) + H(X23) + H(Z2) + H(X13) + H(X11) ≥2(H(Z2, X32) + H(Z2, X11) + H(Z1, X12))
**English:** 3M1 + 5M2 + 3R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + 2R(3,2) ≥2(2H(Z2) + H(X32) + H(X11) + H(Z1) + H(X12)) + H(Z1) + H(X23) + H(Z2) + H(X13) + H(X11) ≥2(H(Z2, X32) + H(Z2, X11) + H(Z1, X12))


<a id="pdf-page-91"></a>
## PDF page 91

<a id="H174"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S636"></a>
**Original · PDF p.91:** + H(Z1, X23) + H(Z2, X13) + H(X11) =2(H(W2, Z2, X32) + H(W1, Z2, X11) + H(W1, Z1, X12)) + H(W2, Z1, X23) + H(W3, Z2, X13) + H(X11) ≥2(H(W2, Z2, X32) + H(W1, Z1, Z2, X11, X12) + H(W1)) + H(W2, Z1, X23) + H(W3, Z2, X13) + H(X11) =2(H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X12) + H(W1)) + H(W2, Z1, X23) + H(W3, Z2, X13) + H(X11) ≥2(H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X12, X32) + H(W1)) + H(W2, Z1, X23) + H(W3, Z2, X13) + H(X11) =2(H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X12, X32) + H(W1)) + H(W2, Z1, X23) + H(W3, Z2, X13) + H(X11) ≥2H(W1, W2, W3) + 2H(W1) + H(W2, Z2, X11) + H(W2, Z2) + H(W2, Z1, X23) + H(W3, Z2, X13) ≥2H(W1, W2, W3) + 2H(W1) + H(W2, Z2, X11) + H(W2) + H(W2, Z1, Z2, X23) + H(W3, Z2, X13) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2, Z2, X11) + H(W2) + H(W2, W3, Z1, Z2, X23) + H(W3, Z2, X13) ≥2H(W1, W2, W3) + 2H(W1) + H(W1, W2, Z2, X11) + H(W2) + H(W2, W3, Z1, Z2, X13, X23) + H(W3, Z2) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2, Z2, X11) + H(W2) + H(W1, W2, W3, Z1, Z2, X13, X23) + H(W3, Z2) ≥3H(W1, W2, W3) + 2H(W1) + H(W2) + H(Z2) + H(W1, W2, W3, Z2, X11) =4H(W1, W2, W3) + 2H(W1) + H(W2) + H(Z2) =6F1 + 5F2 + 4F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 3M1 + 4M2 + 3R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + 2R(3,2) ≥6F1 + 5F2 + 4F3
**English:** + H(Z1, X23) + H(Z2, X13) + H(X11) =2(H(W2, Z2, X32) + H(W1, Z2, X11) + H(W1, Z1, X12)) + H(W2, Z1, X23) + H(W3, Z2, X13) + H(X11) ≥2(H(W2, Z2, X32) + H(W1, Z1, Z2, X11, X12) + H(W1)) + H(W2, Z1, X23) + H(W3, Z2, X13) + H(X11) =2(H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X12) + H(W1)) + H(W2, Z1, X23) + H(W3, Z2, X13) + H(X11) ≥2(H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X12, X32) + H(W1)) + H(W2, Z1, X23) + H(W3, Z2, X13) + H(X11) =2(H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X12, X32) + H(W1)) + H(W2, Z1, X23) + H(W3, Z2, X13) + H(X11) ≥2H(W1, W2, W3) + 2H(W1) + H(W2, Z2, X11) + H(W2, Z2) + H(W2, Z1, X23) + H(W3, Z2, X13) ≥2H(W1, W2, W3) + 2H(W1) + H(W2, Z2, X11) + H(W2) + H(W2, Z1, Z2, X23) + H(W3, Z2, X13) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2, Z2, X11) + H(W2) + H(W2, W3, Z1, Z2, X23) + H(W3, Z2, X13) ≥2H(W1, W2, W3) + 2H(W1) + H(W1, W2, Z2, X11) + H(W2) + H(W2, W3, Z1, Z2, X13, X23) + H(W3, Z2) =2H(W1, W2, W3) + 2H(W1) + H(W1, W2, Z2, X11) + H(W2) + H(W1, W2, W3, Z1, Z2, X13, X23) + H(W3, Z2) ≥3H(W1, W2, W3) + 2H(W1) + H(W2) + H(Z2) + H(W1, W2, W3, Z2, X11) =4H(W1, W2, W3) + 2H(W1) + H(W2) + H(Z2) =6F1 + 5F2 + 4F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 3M1 + 4M2 + 3R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + 2R(3,2) ≥6F1 + 5F2 + 4F3

<a id="H175"></a>
### 34. 证明公式(3.91):
**English:** 34. ProofEquation(3.91):

<a id="S637"></a>
**Original · PDF p.91:** 3M1 + 6M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + R(3,1) + 2R(3,2) ≥3H(Z1) + 6H(Z2) + 2H(X11) + H(X13) + 2H(X21)
**English:** 3M1 + 6M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + R(3,1) + 2R(3,2) ≥3H(Z1) + 6H(Z2) + 2H(X11) + H(X13) + 2H(X21)


<a id="pdf-page-92"></a>
## PDF page 92

<a id="S638"></a>
**Original · PDF p.92:** + H(X22) + H(X31) + 2H(X32) ≥H(Z2, X13) + H(Z2, X32) + H(Z1, X22) + H(Z2, X21) + H(Z2, X31) + H(Z1, X11) + H(Z2, X32) + H(Z2, X21) + H(Z1, X11) =H(W3, Z2, X13) + H(W2, Z2, X32) + H(W2, Z1, X22) + H(W1, Z2, X21) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(W2, Z2, X32) + H(W1, Z2, X21) + H(W1, Z1, X11) ≥H(W3, Z2, X13) + H(W2, Z1, Z2, X22, X32) + H(W2) + H(W1, Z2, X21) + H(W1, Z1, Z2, X11, X31) + H(W1) + H(W2, Z2, X32) + H(W1, Z1, Z2, X11, X21) + H(W1) =H(W3, Z2, X13) + H(W2, W3, Z1, Z2, X22, X32) + H(W1, Z2, X21) + H(W1, W3, Z1, Z2, X11, X31) + H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X21) + 2H(W1) + H(W2) ≥H(W3, Z2) + H(W2, W3, Z1, Z2, X13, X22, X32) + H(W1, Z2) + H(W1, W3, Z1, Z2, X11, X21, X31) + H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X21, X32) + 2H(W1) + H(W2) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X13, X22, X32) + H(W1, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) + H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + 2H(W1) + H(W2) ≥3H(W1, W2, W3) + 2H(W1) + H(W2) + H(W2, W3, Z2) + H(Z2) + H(W1, Z2) ≥3H(W1, W2, W3) + 2H(W1) + H(W2) + H(W1, W2, W3, Z2) + 2H(Z2) =4H(W1, W2, W3) + 2H(W1) + H(W2) + 2H(Z2) =6F1 + 5F2 + 4F3 + 2H(Z2) 代入不等式M2 ≥H(Z2)可得:
**English:** + H(X22) + H(X31) + 2H(X32) ≥H(Z2, X13) + H(Z2, X32) + H(Z1, X22) + H(Z2, X21) + H(Z2, X31) + H(Z1, X11) + H(Z2, X32) + H(Z2, X21) + H(Z1, X11) =H(W3, Z2, X13) + H(W2, Z2, X32) + H(W2, Z1, X22) + H(W1, Z2, X21) + H(W1, Z2, X31) + H(W1, Z1, X11) + H(W2, Z2, X32) + H(W1, Z2, X21) + H(W1, Z1, X11) ≥H(W3, Z2, X13) + H(W2, Z1, Z2, X22, X32) + H(W2) + H(W1, Z2, X21) + H(W1, Z1, Z2, X11, X31) + H(W1) + H(W2, Z2, X32) + H(W1, Z1, Z2, X11, X21) + H(W1) =H(W3, Z2, X13) + H(W2, W3, Z1, Z2, X22, X32) + H(W1, Z2, X21) + H(W1, W3, Z1, Z2, X11, X31) + H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X21) + 2H(W1) + H(W2) ≥H(W3, Z2) + H(W2, W3, Z1, Z2, X13, X22, X32) + H(W1, Z2) + H(W1, W3, Z1, Z2, X11, X21, X31) + H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X21, X32) + 2H(W1) + H(W2) =H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X13, X22, X32) + H(W1, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) + H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + 2H(W1) + H(W2) ≥3H(W1, W2, W3) + 2H(W1) + H(W2) + H(W2, W3, Z2) + H(Z2) + H(W1, Z2) ≥3H(W1, W2, W3) + 2H(W1) + H(W2) + H(W1, W2, W3, Z2) + 2H(Z2) =4H(W1, W2, W3) + 2H(W1) + H(W2) + 2H(Z2) =6F1 + 5F2 + 4F3 + 2H(Z2) 代入不等式M2 ≥H(Z2)可得:


<a id="pdf-page-93"></a>
## PDF page 93

<a id="H176"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S639"></a>
**Original · PDF p.93:** 3M1 + 4M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + R(3,1) + 2R(3,2) ≥6F1 + 5F2 + 4F3
**English:** 3M1 + 4M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + R(3,1) + 2R(3,2) ≥6F1 + 5F2 + 4F3

<a id="H177"></a>
### 35. 证明公式(3.92):
**English:** 35. ProofEquation(3.92):

<a id="S640"></a>
**Original · PDF p.93:** 3M1 + 5M2 + 2R(1,2) + R(1,3) + 3R(2,1) + R(2,3) + 2R(3,2) ≥3H(Z1) + 5H(Z2) + 2H(X21) + H(X13) + 3H(X21) + H(X23) + 2H(X32) ≥H(Z2, X21, X32) + 2(H(Z2, X21) + H(Z1, X12)) + H(Z2, X32) + H(Z2, X13) + H(Z1, X23) =H(W1, W2, Z2, X21, X32) + 2(H(W1, Z2, X21) + H(W1, Z1, X12)) + H(W2, Z2, X32) + H(W3, Z2, X13) + H(W2, Z1, X23) ≥H(W1, W2, Z2, X21, X32) + 2(H(W1, Z1, Z2, X12, X21) + H(W1)) + H(W2, Z2, X32) + H(W3, Z2, X13) + H(W2, Z1, X23) =H(W1, W2, Z2, X21, X32) + 2H(W1, W2, Z1, Z2, X12, X21) + H(W2, Z2, X32) + H(W3, Z2, X13) + H(W2, Z1, X23) + 2H(W1) ≥H(W1, W2, Z2, X21) + H(W1, W2, Z1, Z2, X12, X21, X32) + H(W2, Z2) + H(W1, W2, Z1, Z2, X12, X21, X32) + H(W3, Z2, X13) + H(W2, Z1, X23) + 2H(W1) =H(W1, W2, Z2, X21) + H(W2, Z2) + H(W2, Z1, X23) + 2H(W1, W2, W3, Z1, Z2, X12, X21, X32) + H(W3, Z2, X13) + 2H(W1) ≥H(W1, W2, Z2, X21) + H(W2, Z1, Z2, X23) + H(W2) + 2H(W1, W2, W3) + H(W3, Z2, X13) + 2H(W1) =H(W1, W2, Z2, X21) + H(W2, W3, Z1, Z2, X23) + H(W3, Z2, X13) + 2H(W1) + H(W2) + 2H(W1, W2, W3) ≥H(W1, W2, Z2, X21) + H(W3, Z2) + H(W2, W3, Z1, Z2, X13, X23) + 2H(W1)
**English:** 3M1 + 5M2 + 2R(1,2) + R(1,3) + 3R(2,1) + R(2,3) + 2R(3,2) ≥3H(Z1) + 5H(Z2) + 2H(X21) + H(X13) + 3H(X21) + H(X23) + 2H(X32) ≥H(Z2, X21, X32) + 2(H(Z2, X21) + H(Z1, X12)) + H(Z2, X32) + H(Z2, X13) + H(Z1, X23) =H(W1, W2, Z2, X21, X32) + 2(H(W1, Z2, X21) + H(W1, Z1, X12)) + H(W2, Z2, X32) + H(W3, Z2, X13) + H(W2, Z1, X23) ≥H(W1, W2, Z2, X21, X32) + 2(H(W1, Z1, Z2, X12, X21) + H(W1)) + H(W2, Z2, X32) + H(W3, Z2, X13) + H(W2, Z1, X23) =H(W1, W2, Z2, X21, X32) + 2H(W1, W2, Z1, Z2, X12, X21) + H(W2, Z2, X32) + H(W3, Z2, X13) + H(W2, Z1, X23) + 2H(W1) ≥H(W1, W2, Z2, X21) + H(W1, W2, Z1, Z2, X12, X21, X32) + H(W2, Z2) + H(W1, W2, Z1, Z2, X12, X21, X32) + H(W3, Z2, X13) + H(W2, Z1, X23) + 2H(W1) =H(W1, W2, Z2, X21) + H(W2, Z2) + H(W2, Z1, X23) + 2H(W1, W2, W3, Z1, Z2, X12, X21, X32) + H(W3, Z2, X13) + 2H(W1) ≥H(W1, W2, Z2, X21) + H(W2, Z1, Z2, X23) + H(W2) + 2H(W1, W2, W3) + H(W3, Z2, X13) + 2H(W1) =H(W1, W2, Z2, X21) + H(W2, W3, Z1, Z2, X23) + H(W3, Z2, X13) + 2H(W1) + H(W2) + 2H(W1, W2, W3) ≥H(W1, W2, Z2, X21) + H(W3, Z2) + H(W2, W3, Z1, Z2, X13, X23) + 2H(W1)


<a id="pdf-page-94"></a>
## PDF page 94

<a id="S641"></a>
**Original · PDF p.94:** + H(W2) + 2H(W1, W2, W3) =H(W1, W2, Z2, X21) + H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X13, X23) + 2H(W1) + H(W2) + 2H(W1, W2, W3) ≥H(W1, W2, W3, Z2, X21) + H(Z2) + 3H(W1, W2, W3) + 2H(W1) + H(W2) =4H(W1, W2, W3) + 2H(W1) + H(W2) + H(Z2) =6F1 + 5F2 + 4F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 3M1 + 4M2 + 2R(1,2) + R(1,3) + 3R(2,1) + R(2,3) + 2R(3,2) ≥6F1 + 5F2 + 4F3
**English:** + H(W2) + 2H(W1, W2, W3) =H(W1, W2, Z2, X21) + H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X13, X23) + 2H(W1) + H(W2) + 2H(W1, W2, W3) ≥H(W1, W2, W3, Z2, X21) + H(Z2) + 3H(W1, W2, W3) + 2H(W1) + H(W2) =4H(W1, W2, W3) + 2H(W1) + H(W2) + H(Z2) =6F1 + 5F2 + 4F3 + H(Z2) 代入不等式M2 ≥H(Z2)可得: 3M1 + 4M2 + 2R(1,2) + R(1,3) + 3R(2,1) + R(2,3) + 2R(3,2) ≥6F1 + 5F2 + 4F3

<a id="H178"></a>
### 36. 证明公式(3.93):
**English:** 36. ProofEquation(3.93):

<a id="S642"></a>
**Original · PDF p.94:** 3M1 + 6M2 + 3R(1,1) + 2R(2,1) + R(2,3) + 2R(3,1) + R(3,2) ≥3H(Z1) + 6H(Z2) + 3H(X11) + 2H(X21) + H(X23) + 2H(X31) + H(X32) ≥H(Z2, X32) + H(Z2, X21) + H(Z1, X11) + H(Z2, X21) + 2(H(Z2, X31) + H(Z1, X11)) + H(Z2, X23) =H(W2, Z2, X32) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(W1, Z2, X21) + 2(H(W1, Z2, X31) + H(W1, Z1, X11)) + H(W3, Z2, X23) ≥H(W2, Z2, X32) + H(W1, Z1, Z2, X11, X21) + H(W1) + H(W1, Z2, X21) + 2(H(W1, Z1, Z2, X11, X31) + H(W1)) + H(W3, Z2, X23) =H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X21) + H(W1, Z2, X21) + 2H(W1, W3, Z1, Z2, X11, X31) + H(W3, Z2, X23) + 3H(W1) ≥H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W1, Z2) + H(W1, W3, Z1, Z2, X11, X21, X31) + H(W3, Z2) + H(W1, W3, Z1, Z2, X11, X23, X31) + 3H(W1)
**English:** 3M1 + 6M2 + 3R(1,1) + 2R(2,1) + R(2,3) + 2R(3,1) + R(3,2) ≥3H(Z1) + 6H(Z2) + 3H(X11) + 2H(X21) + H(X23) + 2H(X31) + H(X32) ≥H(Z2, X32) + H(Z2, X21) + H(Z1, X11) + H(Z2, X21) + 2(H(Z2, X31) + H(Z1, X11)) + H(Z2, X23) =H(W2, Z2, X32) + H(W1, Z2, X21) + H(W1, Z1, X11) + H(W1, Z2, X21) + 2(H(W1, Z2, X31) + H(W1, Z1, X11)) + H(W3, Z2, X23) ≥H(W2, Z2, X32) + H(W1, Z1, Z2, X11, X21) + H(W1) + H(W1, Z2, X21) + 2(H(W1, Z1, Z2, X11, X31) + H(W1)) + H(W3, Z2, X23) =H(W2, Z2, X32) + H(W1, W2, Z1, Z2, X11, X21) + H(W1, Z2, X21) + 2H(W1, W3, Z1, Z2, X11, X31) + H(W3, Z2, X23) + 3H(W1) ≥H(W2, Z2) + H(W1, W2, Z1, Z2, X11, X21, X32) + H(W1, Z2) + H(W1, W3, Z1, Z2, X11, X21, X31) + H(W3, Z2) + H(W1, W3, Z1, Z2, X11, X23, X31) + 3H(W1)


<a id="pdf-page-95"></a>
## PDF page 95

<a id="H179"></a>
### 第三章 三文件两用户完全异构情况下的编码缓存研究
**English:** Chapter 3 Coded caching with three files and two users in the fully heterogeneous setting

<a id="S643"></a>
**Original · PDF p.95:** =H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W1, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) + H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X11, X23, X31) + 3H(W1) ≥3H(W1, W2, W3) + 3H(W1) + H(W2, W3, Z2) + H(Z2) + H(W1, Z2) ≥3H(W1, W2, W3) + 3H(W1) + H(W1, W2, W3, Z2) + 2H(Z2) =4H(W1, W2, W3) + 3H(W1) + 2H(Z2) =7F1 + 4F2 + 4F3 + 2H(Z2) 代入不等式M2 ≥H(Z2)可得: 3M1 + 4M2 + 3R(1,1) + 2R(2,1) + R(2,3) + 2R(3,1) + R(3,2) ≥7F1 + 4F2 + 4F3
**English:** =H(W2, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X32) + H(W1, Z2) + H(W1, W2, W3, Z1, Z2, X11, X21, X31) + H(W3, Z2) + H(W1, W2, W3, Z1, Z2, X11, X23, X31) + 3H(W1) ≥3H(W1, W2, W3) + 3H(W1) + H(W2, W3, Z2) + H(Z2) + H(W1, Z2) ≥3H(W1, W2, W3) + 3H(W1) + H(W1, W2, W3, Z2) + 2H(Z2) =4H(W1, W2, W3) + 3H(W1) + 2H(Z2) =7F1 + 4F2 + 4F3 + 2H(Z2) 代入不等式M2 ≥H(Z2)可得: 3M1 + 4M2 + 3R(1,1) + 2R(2,1) + R(2,3) + 2R(3,1) + R(3,2) ≥7F1 + 4F2 + 4F3

<a id="S644"></a>
**Original · PDF p.95:** 综上，本节证明了去对称化后86 个紧致不等式的正确性。将这些不等式经对称性扩展， 可得描述该14 维多面锥体的所有面不等式；由于对称扩展部分篇幅较长，相关内容置 于附录A中。进一步地，利用cddlib 的面点转换算法，求得上一节所列刻画该锥体的所 有生成元。
**English:** In summary, this section confirms the correctness of 86 tight variations after sysysysysymization. These variations are symmysymsymmetric extensions that describe all the face variations of the 14-D multi-face cones, it is possible to describe all the 14-dimensional polyc face variations of the 14-dimensional polyc face conce all of the 14-dimensional polyc face cones, and the content is placed in appendix A because of the length of the sysysysyms extensions. Further, using the face-point conversion algorithm of cdddlib, the cap conversion algorithms used to obtain the yield elements of the conic to be carm the concoma that are listed in the previous section.


<a id="pdf-page-96"></a>
## PDF page 96


<a id="pdf-page-97"></a>
## PDF page 97

<a id="H180"></a>
### 第四章两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="H181"></a>
### 4.1 引言
**English:** 4.1 Introduction

<a id="S645"></a>
**Original · PDF p.97:** 本章主要研究Ravindrakumar 等人提出的安全编码缓存问题[32]。该模型在传统编码 缓存模型的基础上，新增了信息论安全约束：每个用户不能获取其未申请文件的任何信 息。该模型具有现实应用价值，以付费视频服务为例，用户请求某一付费视频并完成支 付后，系统需利用放置阶段设计的本地缓存降低高峰时段的网络负载，同时保证用户无 法获取任何未付费视频的内容。 对于安全编码缓存模型的研究，众多研究者关注了文件大小相等且缓存容量相等 时，任意N 或任意K 的情况。与上述研究不同，本章关注更具体的文件数与用户数，但 对文件大小与缓存容量采用更具一般性的异构假设。具体而言，本章研究N = 2 个文 件、K = 2 个用户的情况，其中文件大小与缓存容量均为异构设置。本章对所有请求组 合所对应的传输阶段所需传输速率进行多目标线性规划，对各种情况下的传输速率进行 权衡，求解帕累托最优解。因此，本章结果可直接反映各种请求情况下传输阶段的传输 速率，并可进一步观测平均传输速率与峰值传输速率。 与上一章相同，本章同样考虑了该问题所对应的高维多面锥体。N = 2 个文件、 K = 2 个用户共有(d1, d2) ∈{(1, 1), (1, 2), (2, 1), (2, 2)} 四种请求组合，共8 个随机变量需 要关注。本章分别利用Benson 算法与cddlib 算法实现了高维多面锥体的面点转换，求解 出了相同的8 维极方向，即描述该8 维锥体的生成元，共三条，分别为[1, 1, 1, 1, 1, 1, 1, 1]、 [1, 0, 1, 1, 1, 1, 1, 0] 与[0, 1, 1, 1, 0, 1, 1, 1]。随后，本章对每条生成元构造了满足所有约束 条件的编码缓存方案，并给出了如何通过线性组合构建一般情况的编码缓存方案。此 外，本章计算并分析了该模型下的平均传输速率Raver = 1
**English:** Unlike the above-mentioned study, which has practical applications, where the number of more specific documents is a matter of number and number of users, the chapter focuses on more specific transmission rates, but uses more general variants assumptions for the volume of documents and the capacity of the buffer capacity. In this chapter, the same transmission rates are calculated for the same transmission rates. The frequency of transmissions is calculated. The frequency of transmission rates is calculated at the same speeds, which are the same speeds, and the speeds of transmission rates are the same. The frequency of transmission rates are the most high. This chapter has used the Benson algorithm to calculate the coded caching formula for each of the generation met all constraints, using the Benson algorithm and the cddlib algorithms, and has solved the same eight-dimensional directions, which describe the generation of the 8-dimensional cone conic cone, which are three of the eight-dimensional units, each of which in three articles, , and , respectively. The chapter then constructed a code cache for each of the generation met a linear buffer, which, through a linear was, and analysed, and analysed,

<a id="E242"></a>
**Equation E242 · PDF p.97 · low confidence**

**Original source text:** 4(3 max{F1, F2} + min{F1, F2})

![Original equation E242](assets/equations/E242.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S646"></a>
**Original · PDF p.97:** 与峰值传输速率Rworst = max{F1, F2}，并证明了为保证编码的安全性，最优解需满足用 户1 与用户2 的缓存容量相等。同时，本章所求解的结果也验证了Ravindrakumar 等人 在[32] 中关于文件大小相等且缓存容量相等的特殊情况下，M = 1 时最小化最大传输速 率的最优解为R = 1 的结论。 在下面的章节中，第二节详细介绍了N = 2 个文件、K = 2 个用户的安全编码缓 存模型，列举了该问题需要满足的所有约束；第三节列举了利用面点转换求解出的三条 生成元，对其进行了可达性证明，并给出了三条生成元所对应的编码方案及其确定性与 安全性证明；第四节对描述该问题所对应的8 维锥体的面不等式进行了推导，这些面不 等式经由cddlib 的面点转换算法或Benson 算法进行多目标线性规划求解帕累托最优解， 即可得出第三节中的所有生成元，本章对所有不等式进行了推导，并证明了这些不等式 的紧致性。
**English:** In the section below, section II details the N = 2 documents, user security buffer models, listing all constraints that the issue needs to meet, and listing all constraints that the problem needs to meet; section III lists three meta-memes to be solved using face-point conversions, producing them with a reaching certificate of accessibility, and providing a formula for the code and determination and safety of the principle of safety and safety of the three corresponding metres to produce the maximum transmission rate at M = 1 . Section IV below provides a detailed description of the different surface-based and variable-level simulations of the 8-dimensional condials that describe the 8-dimensional condials to which the issue corresponds, which are not all the key-lines for the extraction of these signals and the cutting-lines of the signals and the cutting-lines of all the bright-linedliblb-ed and the cutting-downs of the signals and the cutting-lines of the signals and the cutting-lines of the signals.


<a id="pdf-page-98"></a>
## PDF page 98

<a id="C008"></a>
**Source caption · PDF p.98:** 图4-1 N = 2 个文件和K = 2 个用户的异构编码缓存系统
**English caption:** Figure 4-1 Heterogeneous coded caching system with N = 2 files and K = 2 users

![Figure F003, PDF p.98](assets/figures/fig-4-1.png)

Figure labels are preserved in the original crop; the caption translation is supplied above.

<a id="H182"></a>
### 4.2 系统模型
**English:** 4.2 System model

<a id="S647"></a>
**Original · PDF p.98:** 本节介绍N = 2 个文件、K = 2 个用户情况下附加安全性约束的编码缓存问题模 型。该模型以Maddah-Ali 与Niesen 在文献[42] 中提出的中心化(N, K) = (2, 2) 编码缓存 网络为基础，附加了文件内容泄露为零的相关约束。模型如图4-1所示。在该网络模型 中，中央服务器可访问一个数据库，该数据库共存储了W1 与W2 两个文件，两个文件 相互独立且大小不相等，文件1 的大小H(W1) 为F1，文件2 的大小H(W2) 为F2。两 个用户通过无差错的共享链路接入服务器，且两个用户的缓存容量不相等，用户1 的本 地缓存Z1 的大小H(Z1) 为M1，用户2 的本地缓存Z2 的大小H(Z2) 为M2。与基本编 码缓存模型不同，安全性约束要求每个用户不能从本地缓存与中央服务器发送的传输信 号中获取任何其未申请文件的信息。因此，在基础模型之上还需引入若干均匀分布的随 机变量用于加密，以保证编码方案的安全性。本章将这些随机变量的集合记为T，关于 集合T 的大小及其中元素的长度暂不作设定，将在后续给出具体编码缓存方案时详细 说明。 整个系统同样分为放置阶段与传输阶段两个阶段。在放置阶段，与传统编码缓存问 题不同，传统编码缓存问题中用户本地缓存的内容可由所有文件信息确定，因此本地缓 存的编码函数仅以所有文件作为变量；而安全性约束引入了用于加密的随机变量，在需 要确保安全性的情况下，用户本地缓存的内容需由文件内容与引入的随机变量密钥共同 构成。因此，该阶段的编码函数为：
**English:** This section presents a model for a code-code-cache problem model based on N = 2 files, and the code-code-cache-cache-of-security-condials attached to the situation of users. This section describes the associated constraints attached to the leak of the document with zero-free content. The model is described in figure 4-1. In the network model, the central server has access to a database where the W1 and the W2 files are stored together with two W2 files, which are separate and not equal in size, the size of the file 1 H (W1) is F1 and the size of the document 2 H (W2) is F2 and the size of the document 2 is 2 H (W2) is F2. The two users access the server through a non-wred, shared chain-of-accessed network, and the two users have different storage capacity. The user 's primary storage of the Z1 (Z1) is separate and the local M1 message is not required for the secure distribution of the secure mode. The secure mode is used for the secure distribution of the secure mode. The secure of the mode is not the This chapter takes the sum of these random variables as T, and the size of the pool T and the length of the elements in it is not set for the collection T and the size of the elements in it, the details of which will be detailed when the specific code cache is given as a specific code cache are given. The whole system is equally divided into the placement phase and the delivery phase. At the placement stage, unlike traditional code cache questions, the local user 's local cache in the traditional code cache question can be determined by all file information, unlike traditional code cache questions. Unlike traditional code cache questions, the local user 's local cache in traditional code cache questions can be determined by all file information, so the local cache encoding function is only all files as variables; the security constraint introduces random variables for encryption; where security constraints introduce the random variable for encryption, the local user 's local cache content needs to be made together with the file content and the random variable key that is introduced. The function of the encoding function for this phase is therefore: The local encoding function is: the content of the document and the random variable key that is introduced. The function is therefore the stage.

<a id="E243"></a>
**Equation E243 · PDF p.98 · low confidence**

**Original source text:** Zk = ϕk(W1, W2, T), k = 1, 2 (4.1)

![Original equation E243](assets/equations/E243.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S648"></a>
**Original · PDF p.98:** 在随后的传输阶段，用户从中央服务器接入的数据库中请求文件，用dk 表示用户 k 所请求文件的索引（例如d1 = 2 表示用户1 请求文件2）。将两个用户的请求组合定
**English:** During the subsequent delivery phase, the user requests files from a database connected to the central server from a central server-accessed database from the following transmission stage, the user requests files from the central server-access database, and uses dk to indicate the index of the requested files by the user k user to the index of the requested files by the user k (e. e. e. d1 = 2 for the requested files (e. e. d1 = 2 for the requested file by the user 1 request file for file 2). To combine the requests of two users with the request of two users to set a specified request by the two users to group the requests of two users and to combine the requests of two users to set the request by the two users to group the request by the two users in a specified request file for 2.


<a id="pdf-page-99"></a>
## PDF page 99

<a id="H183"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="S649"></a>
**Original · PDF p.99:** 义为一个需求，记为d，即d = (d1, d2)。对于N = 2 个文件、K = 2 个用户的情况，d 共有(1, 1), (1, 2), (2, 1), (2, 2) 四种情况。中央服务器接收到需求d 后，以组播的形式向 两个用户发送对应的传输信号Xd。同样地，由于需要保证传输的安全性，传输信号的 内容不仅由文件内容确定，还需考虑用于加密的随机变量密钥。传输信号的编码函数如 下：
**English:** d, d = (d1, d2, d2, which is a need, is recorded as d, or d, d = (d1, d1, d2). For N = 2 files, users of , d has four scenarios of N = 1, 1), (1, 2) 1, (1), (2) 2, (2) 1, (2, 1), (2, 1), (2, 2), (2, 2) four scenarios, d, d, d, d, d, d, d, d, d, d. 2, for N = 2 files, users, d has four scenarios. Once the central server receives the need, d is received by the central server, the corresponding transmission signal Xd is sent to both users in the form of a broadcast. Similarly, because of the need to ensure the safety of the transmission, the content of the transmission signal is determined not only by the contents of the file, but also by the random variable key for encryption. The code function for transmitting the transmission signal is as follows:

<a id="E244"></a>
**Equation E244 · PDF p.99 · low confidence**

**Original source text:** Xd = ψd(W1, W2, T), ∀d ∈[1 : 2]2 (4.2)

![Original equation E244](assets/equations/E244.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S650"></a>
**Original · PDF p.99:** 将需求d 对应的传输阶段所需传输速率定义为Rd，其值为H(Xd)。 最终，该系统首先要求任意用户k 可根据其自身的本地缓存与中央服务器发送的传 输信号恢复出其申请的文件，用条件熵表示该约束如下：
**English:** Defines the transmission rate required for the delivery phase of the delivery phase corresponding to the needdd to define the transmission rate required for the delivery phase of the required demandd as Rd, with the value H (Xd) (Xd). Ultimately, the system first requires that any user k first of the system require that any user k first require that the following constraints be expressed in the form of entropl, expressed as follows, using the condition entropl, according to the condition entropl, the following, depending on the transmission signal sent by its own local cache and the central server, that the transmission signal sent by the central server restores the requested document to its requested document, based on its own local cache and transmission signal sent by the central server The transmission signal sent by the central server transmits the transmission signal to its request to the requested document from its own free user k, depending on its own local cache, and the transmission signal from the requested document from the central server The transmission signal that the requested request is expressed in the following constraint in the following terms in the condition enric:::

<a id="E245"></a>
**Equation E245 · PDF p.99 · low confidence**

**Original source text:** H(Wdk | Zk, Xd) = 0, k = 1, 2 (4.3)

![Original equation E245](assets/equations/E245.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S651"></a>
**Original · PDF p.99:** 与常规编码缓存模型不同，为保证安全性，需令每个用户不能从自身缓存与中央服务器 的传输信号中获取任何其未申请文件的任何内容，用互信息表示该约束如下：
**English:** Unlike conventional code cache models, to ensure safety and security, unlike conventional code cache models, each user needs to be required to prevent it from obtaining from its own cache and central server transmission signal any content of any of its unsolicited file from its own cache and central server transmission signal, and to express the constraint by means of inter-information as follows: The following is expressed in the following terms of the constraint using inter-information:

<a id="E246"></a>
**Equation E246 · PDF p.99 · low confidence**

**Original source text:** I(W[N]\{dk}; Zk, Xd) = 0, k = 1, 2 (4.4)

![Original equation E246](assets/equations/E246.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S652"></a>
**Original · PDF p.99:** 将文件大小、缓存容量以及四种需求所需的传输速率构建为一个向量[F1, F2, M1, M2, R(1,1), R(1,2), R(2,1), R(2,2)]，在满足所有香农熵不等式与系统约束的条件下，对该向量的 8 个分量进行联合优化，求解该编码缓存问题所对应的8 维空间锥体的生成元。本章的 目标是在满足上述所有约束的条件下，联合优化这8 个分量，求解其帕累托最优解。帕 累托最优解即为该问题所对应的生成元，在此基础上构造出各生成元的编码方案，其他 一般情况的编码方案均可通过这些生成元的编码方案线性组合生成。
**English:** The output rate required to construct the file size, cache capacity and the transmission rate required for four requirements to be constructed into a vector [F1, F1, F2, M1, M2, M2, R(1, 1), R(1, 2), R(1, R(1, 2, 1), R(2, 1), R(2, 2)], where the file size, the cache capacity and the transmission rate required for four requirements are constructed as a vector [F1, F2, F2, M1, M1, M2, R(1, R(1, 1, 1, R1, R1, R(, 2, 2, 2], and the 8-points of the vector are jointly optimized, subject to all the requirements of the agnonaron encoal, to meet all the henan agnonaron variable and system constraints, and to solve the problem of the coded formulas of the 8-dimensional space cons corresponding to the code of the code cache. The objective is to jointly optimize the 8-dimensional fractions and to solve the parito best-destiles.

<a id="H184"></a>
### 4.3 主要结论
**English:** 4.3 Main results

<a id="S653"></a>
**Original · PDF p.99:** 下面的定理4.3.1给出了描述N = 2 个文件、K = 2 个用户的安全编码缓存网络所 对应的8 维多面锥体的生成元。
**English:** The following theoral 4.3.1 below is the keyation 4.3.1 below, which gives the generation element of the 8-dimensional multi-methal cones of the 8-dimensional multi-cythythocococococococococococococt generation of the 8-dimensional multi-c polyc face cone corresponding to the 8-dimensional multi-cyc polyc polycoric cone generation network describing N = 2 files, 2 files, and the secure code cache network of users, which describes N = 2 files.

<a id="S654"></a>
**Original · PDF p.99:** 定理4.3.1. 对于N = 2 个文件、K = 2 个用户的安全性编码缓存问题，其所有约束在8 维空间中构成的高维多面锥体，可由下面三个生成元表示。
**English:** Theororal 4.3.1.3.1 For N = 2 files, users with secure coded safe-code caches for the N = 2 files, users, all of which are bound to a high-dimensional multi-comether with a high-dimensional polycoceyed polycys con Conses made up of 8 dimensions, can be expressed by the following three generation metytes. The following three generation metyons are the following.

<a id="S655"></a>
**Original · PDF p.99:** 生成元 F1 F2 M1 M2 R(1,1) R(1,2) R(2,1) R(2,2) 1 1 1 1 1 1 1 1 1 2 1 0 1 1 1 1 1 0 3 0 1 1 1 0 1 1 1
**English:** 生成元 F1 F2 M1 M2 R(1,1) R(1,2) R(2,1) R(2,2) 1 2 1 0 3 0 1

<a id="S656"></a>
**Original · PDF p.99:** 根据上述定理，针对不同文件大小的组合，可根据文件的具体大小选择相应的线性 组合系数。下面给出一个具体示例：
**English:** Based on the above the same rationale, depending on the above-mentioned rationale, for a combination of different file sizes, the line-line group grouping coefficients can be selected for the combination of the different file sizes for the combinations of different file sizes depending on the size of the file, depending on the size of the file, depending on the size of the file, the corresponding line size group grouping coefficients can be selected depending on the size of the file. The following is a specific example: The following is a specific example: The following: The following is a specific example: The following: The following: The following:: Here: Here: Here: Here: Here: Here: Here: Here: Here: Here: Here: a specific example:: The following:: The following: Here: Here: Here: Here: Here: Here: Here: Here: Here: Here: Here One


<a id="pdf-page-100"></a>
## PDF page 100

<a id="S657"></a>
**Original · PDF p.100:** 例4.3.1. 假设文件1 的大小F1 = 3 bit、文件2 的大小F2 = 2 bit，求各需求组合下中央 服务器发送传输信号的速率，以及对应方案所需的用户缓存容量。可取2 倍的生成元1 与1 倍的生成元2 进行线性组合：
**English:** Example 4.3.1. Assuming that the size of file 1 is assumed to be F1 = F1 = 3 bit, 3 bit, file 2 F2 = F2 = F2 = 2 bit, and file 2 size F2 = 2 bit, assuming the size of file 1 size F1 = 3 bit, file 2 size F2 = 2 bit, to have the speed rate of transmission signal sent by central servers under the various combinations of needs for central servers to send transmission signals and the user cache capacity needed for the response program to send the transmission signal, and the user cache capacity needed for the response program. It is desirable to combine linear groups of two times the generation element 1 with the generation element 2 of one times the generation dimension of one. Lineo groups: it is desirable to combine linear: 2 times the generation element 1 times the generation element 2 of two times the generation dimension of two.

<a id="E247"></a>
**Equation E247 · PDF p.100 · low confidence**

**Original source text:** 2 × [1, 1, 1, 1, 1, 1, 1, 1] + [1, 0, 1, 1, 1, 1, 1, 0]

![Original equation E247](assets/equations/E247.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E248"></a>
**Equation E248 · PDF p.100 · low confidence**

**Original source text:** = [3, 2, 3, 3, 3, 3, 3, 2]

![Original equation E248](assets/equations/E248.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S658"></a>
**Original · PDF p.100:** 由上述向量可知，对于F1 = 3 bit、F2 = 2 bit 的情况，用户1 与用户2 的缓存容量均为 3 bit。在传输阶段，当请求组合(d1, d2) 为(1, 1)、(1, 2) 或(2, 1) 时，中央服务器会通过共 享链路向两个用户发送大小为3 bit 的传输信号；而当用户1 与用户2 均请求文件2 时， 仅需发送2 bit 的传输信号。
**English:** It is known from the above vectors that in the case of F1 = 3 bit, , the user 1 and user 2 have a buffer capacity of 3 bits for both user 1 and user 2 for both F1 = 3 bit and . At the transmission stage, when the request is combined (d1, d2), (d1, d2) to (1, 1, 1, 1, 2, 2) or ((2, 1), 2) or (2, 1), the central server sends a transmission signal of 3bit size 3 bit to two users via a common access chain to two users; whereas when both user 1 and user 2 request file 2 for file 2, only 2bit transmission signals are sent to two users.

<a id="S659"></a>
**Original · PDF p.100:** 注记4.3.1. 根据定理中给出的三条生成元，可以发现在N = 2 个文件、K = 2 个用户的 安全性编码缓存方案中，用户1 与用户2 的缓存容量保持一致，即M1 = M2。注意这里 并非在求解前添加了令M1 与M2 相等的约束，而是本章求解出的生成元无论经过怎样 的线性组合，都会保持这两个值相等，如下：
**English:** Note 4.3.1. 3.1. Based on the three generation elements given in the algorithm, it is possible to find that in the safe coded cache program for N = 2 files, users of , user 1 is consistent with the user 2 cache capacity of user 2, i. M1 = M2. Note that this is not a place where the same bindings of M1 and M2 are equal to M2 are added before the solution is sought, but rather, the resulting generation elements sought in this chapter will be kept equal in the following values, regardless of their linear combination, regardless of the linear combination of the files and K = 2 X users, in the N = 2 file, user security code cache, which is consistent with the user 2 cache capacity, i. M1 = M2. Note that this is not here to add the same bindings M1 and M2 are equal before the solution, but that the result generated by this chapter will be maintained the same values of these values, however linear combinations, however::

<a id="E249"></a>
**Equation E249 · PDF p.100 · low confidence**

**Original source text:** a[1, 1, 1, 1, 1, 1, 1, 1] + b[1, 0, 1, 1, 1, 1, 1, 0] + c[0, 1, 1, 1, 0, 1, 1, 1]

![Original equation E249](assets/equations/E249.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E250"></a>
**Equation E250 · PDF p.100 · low confidence**

**Original source text:** = [a + b + c, a + b + c, a + b + c, a + b + c, a + b, a + b + c, a + b + c, a + c], a, b, c ≥0

![Original equation E250](assets/equations/E250.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S660"></a>
**Original · PDF p.100:** 可以观察到，无论a, b, c 取何非负值，均有M1 = M2 = a + b + c。 根据上述生成元，可推导出传输阶段的平均传输速率与峰值传输速率，详见下面的 定理4.3.2。
**English:** It can be observed that regardless of the non-ne negative value a, b, b, c, whatever a, b, c is taken, M1 = has M1 = . On the basis of the above-reco generation element, it is possible to deduce the average transmission rate of the average transmission rate during the transmission stage and the peak transmission rate of the transmission stage, as detailed in the Ar Arrange 4.3.3.2 below.

<a id="S661"></a>
**Original · PDF p.100:** 定理4.3.2. 对于N = 2 个文件、K = 2 个用户的安全性编码缓存问题，设文件1 的大小 为F1，文件2 的大小为F2，则传输阶段的平均传输速率Raver 为：
**English:** Theoral 4.3.2.2. For N = 2 files, users ' security code caches for N = 2 files, and users ' security code caches for the security code of 2 files, set file size 1 for file size F1 for file 1 F1 and file 2 for file size F2 for file size F1, and file 2 for file size F2 for file 2 for transport stage average transmission rate of the transmission rate Raver in the transmission stage average transmission rate of the transmission rate Raver is:

<a id="E251"></a>
**Equation E251 · PDF p.100 · low confidence**

**Original source text:** Raver = 3 max{F1, F2} + min{F1, F2}

![Original equation E251](assets/equations/E251.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H185"></a>
### 4 (4.5)
**English:** 4 (4.5)

<a id="S662"></a>
**Original · PDF p.100:** 峰值传输速率Rworst 为：
**English:** The peak transmission rate of transmission is Rworth Rworst: The:::

<a id="E252"></a>
**Equation E252 · PDF p.100 · low confidence**

**Original source text:** Rworst = max{F1, F2} (4.6)

![Original equation E252](assets/equations/E252.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S663"></a>
**Original · PDF p.100:** 证明. 不妨设F1 ≥F2，对该情况下的生成元线性组合方案进行推导：
**English:** Pro. F1 ⁇ F2 may be set F1 ⁇ F2 to ded F1 ⁇ F2 to deduce the generation of metaline line-based portfolio options in the case: Deference to generate metaline line-lined portfolio options:

<a id="E253"></a>
**Equation E253 · PDF p.100 · low confidence**

**Original source text:** (F1 −F2)[1, 0, 1, 1, 1, 1, 1, 0] + F2[1, 1, 1, 1, 1, 1, 1, 1]

![Original equation E253](assets/equations/E253.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E254"></a>
**Equation E254 · PDF p.100 · low confidence**

**Original source text:** = [F1, F2, F1, F1, F1, F1, F1, F2]

![Original equation E254](assets/equations/E254.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S664"></a>
**Original · PDF p.100:** 观察向量的后四维可以发现：
**English:** The last four-dimensional four-dimensional observations of the vector in the last four-dimensional observations of the vector are the following four dimensions that can be observed: the last four-dimensional four dimensions that can be observed in the last four-dimensional observations of the vector can be found: the last four-dimensional four dimensions that can be observed:

<a id="E255"></a>
**Equation E255 · PDF p.100 · low confidence**

**Original source text:** Rworst = R(1,1) = R(1,2) = R(2,1) = F1 = max{F1, F2}

![Original equation E255](assets/equations/E255.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S665"></a>
**Original · PDF p.100:** Raver = 3F1 + F2
**English:** Raver = 3F1 + F2

<a id="E256"></a>
**Equation E256 · PDF p.100 · low confidence**

**Original source text:** 4 = 3 max{F1, F2} + min{F1, F2}

![Original equation E256](assets/equations/E256.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S666"></a>
**Original · PDF p.100:** 4 F2 ≥F1 的情况可按相同方式推导，综合两种情况即得定理4.3.2中的结论。
**English:** The circumstances of 4 F2 ⁇ F1 may be inferred in the same way as the circumstances of 4 F2 ⁇ F1 may be inferred from the same way, that a combination of the two cases is the conclusion in the reasoning 4.3.2 in 4.3.2 that is the same conclusion in the reasoning.


<a id="pdf-page-101"></a>
## PDF page 101

<a id="H186"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="S667"></a>
**Original · PDF p.101:** 注记4.3.2. 保证安全性必然会带来传输速率或缓存容量的增长。采用相同的求解流程对 N = 2 个文件、K = 2 个用户的非安全编码缓存问题进行求解，其中有一条常用的经典 生成元[1, 1, 1, 1, 0.5, 0.5, 0.5, 0.5]，其对应的编码方案为：
**English:** Note 4.3.2..2. The security assurance security will inevitably lead to an increase in transmission speed rate or buffer capacity. The same solver process is used to solve non-safe coded cache problems for files, users, and users, using the same solver-syming process to solve non-safe coded cache problems for files, users, among which is a commonly used classic, generation meta [1, 1, 1, 1, 1, 1, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5], which is the corresponding coding formula for the coding of: 1, 1, 1, 1, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5], which is the corresponding coding formula, which is the corresponding coding formula.

<a id="S668"></a>
**Original · PDF p.101:** Z1 = (W 1
**English:** Z1 = (W 1

<a id="S669"></a>
**Original · PDF p.101:** 1 , W 1 2 ), Z2 = (W 2
**English:** 1 , W 1 2 ), Z2 = (W 2

<a id="S670"></a>
**Original · PDF p.101:** 1 , W 2 2 )
**English:** 1 , W 2 )

<a id="E257"></a>
**Equation E257 · PDF p.101 · low confidence**

**Original source text:** X11 = W1, X12 = W 2

![Original equation E257](assets/equations/E257.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S671"></a>
**Original · PDF p.101:** 1 ⊕W 1 2
**English:** 1 ⊕W 1 2

<a id="S672"></a>
**Original · PDF p.101:** X21 = W 1
**English:** X21 = W 1

<a id="S673"></a>
**Original · PDF p.101:** 1 ⊕W 2 2 , X22 = W2
**English:** 1 ⊕W 2 , X22 = W2

<a id="S674"></a>
**Original · PDF p.101:** 通过观察该编码方案可以发现：当请求组合为用户1 申请文件1、用户2 申请文件2 时， 该方案会使用户1 获得文件2 的一半内容，用户2 获得文件1 的一半内容；当用户1 申 请文件2、用户2 申请文件1 时，该方案同样会造成相互泄露各一半的内容，存在较高 的信息泄露风险。由此可见，对于编码缓存问题，保证安全性必然需要以牺牲缓存容量 或传输速率的最优性为代价。
**English:** By observing the coded program, it can be observed that when the request is requested in combination for user 1. Request file 1 for user 1. The user 2 Request file 2 for user 2 When the request is requested in combination for user 1, the application file 1 for file 2 for half of document 2, and user 2 For user 2 get half of document 1 for user 1 and when user 1 Request 2 and User 2 Request 1 for file 1, the program also causes each other to leak half of each other ' s request for file 1 for each other, with a higher risk of leaking information. Thus, for code cache problems, it is clear that ensuring security necessarily has to be at the expense of the best at the cost of the cache capacity or the speed of transmission.

<a id="H187"></a>
### 4.4 当N = K = 2 时安全性问题的可达性证明
**English:** 4.4 当N = K = 2 时安全性问题的Achievability proof

<a id="S675"></a>
**Original · PDF p.101:** 本节对三个生成元构造具体的编码方案，并对所构造编码方案的确定性与安全性进 行证明。 首先观察生成元[1, 1, 1, 1, 1, 1, 1, 1] 所对应的编码方案。该生成元与已有研究中文件 大小相等且缓存容量相等、M = 1（归一化）情况下的编码缓存方案相同，对应的编码 缓存方案为：
**English:** This section provides a specific coding program for three generation meta-cons construction specific coding options for three generation meta-cons in this section, and a proof of certainty and safety of progress for the cons coding options. First, you first look at the encoding program for the generation of the coding system corresponding to the generation mod . The generation dimension is the same code cache as the files in the study that have been studied that are equal size and cache capacity, and the code cache in the case of (singing down) (singing) is the same code cache scenario as the code cache in the case of (singin ) (singin) (sing) (sing) (sing) (sing) Cache program for the corresponding code The code C Cache option is: The corresponding code The C Ccc option is: The corresponding code The code for the code of the code size equal the same size equal cache size of the same size and the cache

<a id="S676"></a>
**Original · PDF p.101:** M1 = (W 1
**English:** M1 = (W 1

<a id="S677"></a>
**Original · PDF p.101:** 1 ⊕W 1 2 ⊕T2, T1)
**English:** 1 ⊕W 1 2 ⊕T2, T1)

<a id="S678"></a>
**Original · PDF p.101:** M2 = (W 2
**English:** M2 = (W 2

<a id="S679"></a>
**Original · PDF p.101:** 1 ⊕W 2 2 ⊕T1, T2)
**English:** 1 ⊕W 2 ⊕T1, T2)

<a id="S680"></a>
**Original · PDF p.101:** X11 = W1 X12 = (W 2
**English:** X11 = W1 X12 = (W 2

<a id="S681"></a>
**Original · PDF p.101:** 1 ⊕T1, W 1 2 ⊕T2)
**English:** 1 ⊕T1, W 1 2 ⊕T2)

<a id="S682"></a>
**Original · PDF p.101:** X21 = (W 1
**English:** X21 = (W 1

<a id="S683"></a>
**Original · PDF p.101:** 1 ⊕T2, W 2 2 ⊕T1)
**English:** 1 ⊕T2, W 2 ⊕T1)

<a id="S684"></a>
**Original · PDF p.101:** X22 = W2
**English:** X22 = W2

<a id="S685"></a>
**Original · PDF p.101:** 在该情况下，F1 = F2 = F bit，将文件1 分成大小均为F
**English:** In this case, = F bit, in which = F bit, splits file 1 by file 1 with FF1 sizes and sizes of FFF1 sizes and sizes.

<a id="S686"></a>
**Original · PDF p.101:** 2 bit 的两部分W 1 1 与W 2 1 ，将文
**English:** Two parts of 2 bit 2 bits W11 1 and W21 1 of two parts W11 1 and W21 1 for two parts of 2 bit of W1 1 and W21, which will text in text to text in two parts of 2 bit bits of 2 bits W11 1 and W21 1

<a id="S687"></a>
**Original · PDF p.101:** 件2 分成大小均为F
**English:** F size and size, size and size F size and size, size and size, as FF F size and size, size and F size and size, size and size, size and F size and size, size and F size and size, size and F size and size, size and F size and size, size and F size and size, size and F size and size, size and F size and size, size, size and F size and size, size and F size and size, size, size and F size, size and F size, size all size and F size, size, size and F size, size, size and F size all size, size, size, size and F size all size, size F size in size, size, size F

<a id="S688"></a>
**Original · PDF p.101:** 2 bit 的两部分W 1 2 与W 2 2 ，T1 与T2 是大小为F 2 bit 的两个相互独立
**English:** Two parts of W1, 12 and W, 2 and 2, 2, 2, T1, T1 and T2 are two separate parts of two bits of W, 12 and W, 2 and 2, 2 and T1 and T2 of 2 bit and 2 sizes of F, 2 bit size two separate separates, two sizes of F, 2 bit size F, 2 bit size, two sizes of F, 2 bit size, two sizes of F, 2 bit size, two separate separates with two F, 2 bit sizes, two size F, 2 bit size, two sizes of F, 2 bit size, two bit size, two sizes of two separate parts W1, 12 and W, 12 and W, 2 and W, 2, 2, 2, T1, T1 and T2 are two separate separates, two size F, 2 bit size, F, 2 bit size, two bit size F, 2 bit size, two size F, two bit size F, two bit sizes F, two bit, two separates, two separate separates, two separates each

<a id="S689"></a>
**Original · PDF p.101:** 且均匀分布的随机密钥。 首先说明满足生成元[1, 1, 1, 1, 1, 1, 1, 1] 的编码方案：
**English:** The secret key with secret key is distributed in an evenly distributed and evenly distributed, secret key with secret. First, the first description of the encoding program that meets the code to create the generation-gen-e- : the formula for the code to satisfy the code: coding option for the creation of the generator [1, 1, 1, 1, 1, 1, 1, 1]:S: that meets the code to produce [1, 1, 1, 1, 1, 1, 1, 1]:S:Syst the formula for meeting the code to meet the code: that meets the coding of [1, 1, 1, 1, 1, 1, 1, 1]: :X:S.( :S to generate the generation element : :S:S.S. . . The key to the secret which is the secret key that is the secret key. the password. the password. first key with the password. first key

<a id="E258"></a>
**Equation E258 · PDF p.101 · low confidence**

**Original source text:** H(W1) = H(W2) = F bit

![Original equation E258](assets/equations/E258.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S690"></a>
**Original · PDF p.101:** H(M1) = H(W 1
**English:** H(M1) = H(W 1

<a id="E259"></a>
**Equation E259 · PDF p.101 · low confidence**

**Original source text:** 1 ⊕W 1 2 ⊕T2) + H(T1) = F 2 bit + F 2 bit = F bit

![Original equation E259](assets/equations/E259.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S691"></a>
**Original · PDF p.101:** H(M2) = H(W 2
**English:** H(M2) = H(W 2

<a id="E260"></a>
**Equation E260 · PDF p.101 · low confidence**

**Original source text:** 1 ⊕W 2 2 ⊕T1) + H(T2) = F 2 bit + F 2 bit = F bit

![Original equation E260](assets/equations/E260.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-102"></a>
## PDF page 102

<a id="E261"></a>
**Equation E261 · PDF p.102 · low confidence**

**Original source text:** R(1,1) = H(X11) = H(W1) = F bit

![Original equation E261](assets/equations/E261.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E262"></a>
**Equation E262 · PDF p.102 · low confidence**

**Original source text:** R(1,2) = H(X12) = H(W 2

![Original equation E262](assets/equations/E262.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E263"></a>
**Equation E263 · PDF p.102 · low confidence**

**Original source text:** 1 ⊕T1) + H(W 1 2 ⊕T2) = F 2 bit + F 2 bit = F bit

![Original equation E263](assets/equations/E263.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E264"></a>
**Equation E264 · PDF p.102 · low confidence**

**Original source text:** R(2,1) = H(X21) = H(W 1

![Original equation E264](assets/equations/E264.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E265"></a>
**Equation E265 · PDF p.102 · low confidence**

**Original source text:** 1 ⊕T2) + H(W 2 2 ⊕T1) = F 2 bit + F 2 bit = F bit

![Original equation E265](assets/equations/E265.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E266"></a>
**Equation E266 · PDF p.102 · low confidence**

**Original source text:** R(2,2) = H(X22) = H(W2) = F bit

![Original equation E266](assets/equations/E266.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E267"></a>
**Equation E267 · PDF p.102 · low confidence**

**Original source text:** 由此可得八维向量[F1, F2, M1, M2, R(1,1), R(1,2), R(2,1), R(2,2)] = F · [1, 1, 1, 1, 1, 1, 1, 1]，与

![Original equation E267](assets/equations/E267.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S692"></a>
**Original · PDF p.102:** 选用的生成元相符合。 下面证明该编码方案满足每个用户均可完全恢复其所申请的文件，即H(Wdk, Zk, Xd) =
**English:** The selected generation met by the selected generation met the generated met by the selected generation met by the result-sum. The following is evidence that the code program meets the coding program to allow each user to fully restore the file it requested, i. H (Wdk, Zk, Zk, Zk, Zk, Xd)==H(H(Wdk, Zk, Zk, Xd)==(H(Wdk, Zk, Zk, Xd)= (Xd) = (H(Wdk, Zk, Zd) = (H(Xd)=H(Wdk, Zk, Zd) = (H) = (H) = (H) = (Hd) = (H) Xd) = (H) = (H) Xd) = (H) = (H) Xd) (h) (h) Xd) (h) (h) (h) (h)) Xd) (h (h)) Xd) Xd

<a id="E268"></a>
**Equation E268 · PDF p.102 · low confidence**

**Original source text:** H(Zk, Xd), ∀d ∈[1 : 2]2, ∀k ∈[1 : 2]。

![Original equation E268](assets/equations/E268.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H188"></a>
### 1. d = (1,1),(2,2) 时的正确性证明：
**English:** 1. d = (1,1),(2,2) 时的正确性Proof：

<a id="S693"></a>
**Original · PDF p.102:** 当用户1 和用户2 都申请文件1 时, 服务器会直接给用户1 和用户2 明文发送文件 1 的全部内容，无需经过解码恢复，同时申请文件2 时同理。
**English:** When both user1 and user2 request file 1 files, the server will send the full contents of file 1 to the user 1 and user 2 directly to the user 1 and user 2 for the user 2 to send the file 1 file in a clear and explicit text as the file 1 file, without decoding to restore it without the need to decoding it to restore it without the decoding and requesting file 2 to the same effect when you request the file 2 file.

<a id="H189"></a>
### 2. d = (1,2) 时的正确性证明：
**English:** 2. d = (1,2) 时的正确性Proof：

<a id="S694"></a>
**Original · PDF p.102:** 当用户1 申请文件1，用户2 申请文件2 时，此时服务器会向两个用户发送传输 信号X12, 此时用户1 拥有自身缓存的W 1
**English:** When user 1 requests file 1 for file 1 and user 2 for file 2 when user 2 requests file 2 when user 1 requests file 1 and user 2 requests file 2, the server will send a transfer signal X12 to two users, sending the signal X12 to two users, when user 1 has W 1 that has its own cache of W1 saved W 1 that user 1 owns its own W 1 saved W 1 that has its own caches of its own W1 1 W1 saved W1 X12 signal X12, when user 1 has its own W 1 saved W 1 that has its own cache

<a id="S695"></a>
**Original · PDF p.102:** 1 ⊕W 1 2 ⊕T2, T1 和服务器发送的W 2 1 ⊕
**English:** 1 ⁇ W1 ⁇ W1W1 1 xW2 2 ⁇ T2 ⁇ T2 ⁇ T2 ⁇ T2 ⁇ T2, T1, T1 and W21 ⁇ 1 ⁇ ⁇ 1 ⁇ 1 sent by the server and the server sent by the server to the server W221 ⁇ 1 ⁇ 1 ⁇ 1 ⁇ 1 ⁇ 1 for W21 ⁇ 1 ⁇ 1 ⁇ ⁇ 1 ⁇ ⁇ 1 for W21 ⁇ 2 ⁇ T2, ⁇ T2 ⁇ T2, ⁇ T1, T1 and the server sent by the server to the server.

<a id="S696"></a>
**Original · PDF p.102:** T1, W 1
**English:** T1, W 1

<a id="H190"></a>
### 2 ⊕T2。此时自身可以进行如下运算：
**English:** 2 ⁇ T2 ⁇ T2. At this time, you can calculate the following calculation:

<a id="S697"></a>
**Original · PDF p.102:** (W 1 1 ⊕W 1 2 ⊕T2) ⊕(W 1 2 ⊕T2) = W 1 1
**English:** (W 1 ⊕W 1 2 ⊕T2) ⊕(W 1 2 ⊕T2) = W 1

<a id="S698"></a>
**Original · PDF p.102:** (W 2 1 ⊕T1) ⊕T1 = W 2 1
**English:** (W 2 1 ⊕T1) ⊕T1 = W 2 1

<a id="S699"></a>
**Original · PDF p.102:** 而后用户1 可以将W 1
**English:** Then user 1, user 1, then user 1, can take W 1, W 1, 1 to take W 1, W 1 to take W 1 W, W 1 to take W 1 to be W 1, then user 1, then user 1, then user 1, then user 1, then user 1, then user 1, then user 1, 1. 1 after user 1, may use 1. 1 to take W 1, which can take W 1, 1 to W 1 to take W 1 W to W, W 1 to W to take W 1 W to W 1, W 1 to W 1, W 1 to W 1, W 1, W 1, W 1, W 1 to W 1, can be W 1, W 1, can be W 1, can then user 1, then user 1, then user 1, then user 1, then the then user 1.. 1. 1 then. 1. 1. 1. 1, then. 1, then. 1

<a id="S700"></a>
**Original · PDF p.102:** 1 和将W 2 1 组合复原出完整的文件1。
**English:** 1 and combining W211 with W21 and restoring W21 to the full file 1. Resumes full file 1. Full file 1.

<a id="S701"></a>
**Original · PDF p.102:** 同时用户2 拥有自身缓存的W 2
**English:** User2 has 2 user 2 at the same time while user 2 has W2 2 W2 own cache of its own W2 own W22 W2 own cache saved W2 own W2 2 W2 own cache saved W2 2 W2 own caches its own saved W2 W 2

<a id="S702"></a>
**Original · PDF p.102:** 1 ⊕W 2 2 ⊕T1, T2 和服务器发送的W 2 1 ⊕T1, W 1 2 ⊕T2，
**English:** 1 ⁇ W2 2 ⁇ W 2 ⁇ T1, T2, T2 and server sent W2 1 ⁇ T1 ⁇ T1, W1 ⁇ T1, W1 2 ⁇ T2, W2 ⁇ T2, ⁇ T2 ⁇ T2, ⁇ T2 ⁇ T2, ⁇ T2, ⁇ T2, ⁇ T2, ⁇ T2 2, ⁇ T1,, T2, T2 and the server sent W2 1 ⁇ T1, W1 ⁇ T1, W1 ⁇ T1, W1 2 ⁇ T1, W1 2 ⁇ T2, ⁇ T2 ⁇ T2, W1 2 ⁇ T2, W1 ⁇ T2 ⁇ T2, W2 ⁇ T2 ⁇ T2, W2 ⁇ T2 ⁇ T2, ⁇ T2 ⁇ T2 ⁇ T2, ⁇ T2 ⁇ T2, W1 ⁇ T2 ⁇ T2 ⁇ T2 ⁇ TT1 ⁇ T1, T1, T2 and the server sent by the Ws and the server sent W 2 sent W2 X

<a id="S703"></a>
**Original · PDF p.102:** 可以自身进行如下运算：
**English:** The following operations can be performed by itself:

<a id="S704"></a>
**Original · PDF p.102:** (W 2 1 ⊕W 2 2 ⊕T1) ⊕(W 2 1 ⊕T1) = W 2 2
**English:** (W 2 1 ⊕W 2 ⊕T1) ⊕(W 2 1 ⊕T1) = W 2

<a id="S705"></a>
**Original · PDF p.102:** (W 1 2 ⊕T2) ⊕T2 = W 1 2
**English:** (W 1 2 ⊕T2) ⊕T2 = W 1 2

<a id="S706"></a>
**Original · PDF p.102:** 而后用户2 可以将W 1
**English:** Then user 2 can take W 1 to be which user 2 then user 2 can be able to take W 1 to be which can be taken W 1 to W 1 W can be taken to W 1 W then user 2, then 2 then user 2, then user 2, then user 2, then 2, then user 2, then 2, then 2, can use 2 to enable the W 1 to be W 1 to W 1 W can be W 1, W 1, W can W 1, which then user 2

<a id="S707"></a>
**Original · PDF p.102:** 2 和将W 2 2 组合复原出完整的文件2。
**English:** 2 and group W222 to restore complete file 2 to the complete file 2.

<a id="H191"></a>
### 3. d = (2,1) 时的正确性证明：
**English:** 3. d = (2,1) 时的正确性Proof：

<a id="S708"></a>
**Original · PDF p.102:** 当用户1 申请文件2，用户2 申请文件1 时，此时服务器会向两个用户发送传输
**English:** The server will send a transfer file 1 to two users when user1 applies to file 2 when user1 requests file 2 for file 2 and user2 requests file 1 for file 1, the server will send the transfer file 1 from the server to two users when user1 applies file 2 for file 2 and user2 requests file 1 for file 1, and the server will send the transfer file 1 from the server to two users for two users. This time the server will send the transfer to two users. This time the user 1 applies file 2 for file by user1 and user2 for file 2 requests file 2 for file 2 and user2 requests file 1 for file 1, when the user 2 applies file 1, when the user 1 request file 2 for file, the server will send the server to two users for two users at the two users when the server the


<a id="pdf-page-103"></a>
## PDF page 103

<a id="H192"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="S709"></a>
**Original · PDF p.103:** 信号X21, 此时用户1 拥有自身缓存的W 1
**English:** Sign signal X21, when user1 has its own cache W1 W11 of its own W1 of its own cache W1 X21 signal X21, signal X21, when user user1 has its own W1 of its own cache

<a id="S710"></a>
**Original · PDF p.103:** 1 ⊕W 1 2 ⊕T2, T1 和服务器发送的W 1 1 ⊕
**English:** 1 ⁇ W1 ⁇ W1W1 1 xW2 2 ⁇ T2 ⁇ T2 ⁇ T2 ⁇ T2 ⁇ T2, T1, T1 and the server sent W111 ⁇ 1 ⁇ ⁇ 1 ⁇ 1 sent by the server and the server sent by the server W111 ⁇ 1 ⁇ ⁇ 1 ⁇ 1 ⁇ 1 ⁇ 1 sent by the server.

<a id="S711"></a>
**Original · PDF p.103:** T2, W 2
**English:** T2, W 2

<a id="H193"></a>
### 2 ⊕T1。此时自身可以进行如下运算：
**English:** 2 ⁇ T1 ⁇ T1. This time, you can calculate the following calculation by yourself:

<a id="S712"></a>
**Original · PDF p.103:** (W 1 1 ⊕W 1 2 ⊕T2) ⊕(W 1 1 ⊕T2) = W 1 2
**English:** (W 1 ⊕W 1 2 ⊕T2) ⊕(W 1 ⊕T2) = W 1 2

<a id="S713"></a>
**Original · PDF p.103:** (W 2 2 ⊕T1) ⊕T1 = W 2 2
**English:** (W 2 ⊕T1) ⊕T1 = W 2

<a id="S714"></a>
**Original · PDF p.103:** 而后用户1 可以将W 1
**English:** Then user 1, user 1, then user 1, can take W 1, W 1, 1 to take W 1, W 1 to take W 1 W, W 1 to take W 1 to be W 1, then user 1, then user 1, then user 1, then user 1, then user 1, then user 1, then user 1, 1. 1 after user 1, may use 1. 1 to take W 1, which can take W 1, 1 to W 1 to take W 1 W to W, W 1 to W to take W 1 W to W 1, W 1 to W 1, W 1 to W 1, W 1, W 1, W 1, W 1 to W 1, can be W 1, W 1, can be W 1, can then user 1, then user 1, then user 1, then user 1, then the then user 1.. 1. 1 then. 1. 1. 1. 1, then. 1, then. 1

<a id="S715"></a>
**Original · PDF p.103:** 2 和将W 2 2 组合复原出完整的文件2。
**English:** 2 and group W222 to restore complete file 2 to the complete file 2.

<a id="S716"></a>
**Original · PDF p.103:** 同时用户2 拥有自身缓存的W 2
**English:** User2 has 2 user 2 at the same time while user 2 has W2 2 W2 own cache of its own W2 own W22 W2 own cache saved W2 own W2 2 W2 own cache saved W2 2 W2 own caches its own saved W2 W 2

<a id="S717"></a>
**Original · PDF p.103:** 1 ⊕W 2 2 ⊕T1, T2 和服务器发送的W 1 1 ⊕T2, W 2 2 ⊕T1，
**English:** 1 ⁇ WW 2 ⁇ T1, T2, T2 and server sent W 1 ⁇ T1 ⁇ T2, W 2 ⁇ T1, W 2 ⁇ T1 ⁇ T1, T2 and server sent W 1 ⁇ T1 ⁇ T1, ⁇ T2 and server sent W 1 ⁇ T2 and W 2 ⁇ T1 and W 2 ⁇ T1 and server sent W 1 ⁇ T1, ⁇ T2 and server sent W 1 ⁇ T2, W 2 ⁇ T2, 2 ⁇ T1 and W 1 ⁇ T2, 2 ⁇ T1 and W 1 ⁇ T2, 2 ⁇ T1 and server sent W 1 ⁇ T2, W 2 ⁇ T1 and W 1 ⁇ T2, W 2 ⁇ T1 and W 2 ⁇ T1 and server sent by server

<a id="S718"></a>
**Original · PDF p.103:** 可以自身进行如下运算：
**English:** The following operations can be performed by itself:

<a id="S719"></a>
**Original · PDF p.103:** (W 2 1 ⊕W 2 2 ⊕T1) ⊕(W 2 2 ⊕T1) = W 2 1
**English:** (W 2 1 ⊕W 2 ⊕T1) ⊕(W 2 ⊕T1) = W 2 1

<a id="S720"></a>
**Original · PDF p.103:** (W 1 1 ⊕T2) ⊕T2 = W 1 1
**English:** (W 1 ⊕T2) ⊕T2 = W 1

<a id="S721"></a>
**Original · PDF p.103:** 而后用户2 可以将W 1
**English:** Then user 2 can take W 1 to be which user 2 then user 2 can be able to take W 1 to be which can be taken W 1 to W 1 W can be taken to W 1 W then user 2, then 2 then user 2, then user 2, then user 2, then 2, then user 2, then 2, then 2, can use 2 to enable the W 1 to be W 1 to W 1 W can be W 1, W 1, W can W 1, which then user 2

<a id="S722"></a>
**Original · PDF p.103:** 1 和将W 2 1 组合复原出完整的文件1。
**English:** 1 and combining W211 with W21 and restoring W21 to the full file 1. Resumes full file 1. Full file 1.

<a id="S723"></a>
**Original · PDF p.103:** 安全性证明需要说明用户的缓存内容与中央服务器发送的传输信号不能使用户获取任 何其未申请文件的内容，以互信息
**English:** Security certification requires a security certificate that requires a statement that the user's cache content and the transmission signal sent by the central server cannot allow the user to access the contents of the file without applying for the content of the file, so that the information is exchanged, by means of information, to provide inter-information on each other. Security certification requires a statement that the user's cache content and the transmission signal sent by the central server do not allow the user to access the contents of the file that it did not request for the contents of the file to allow the user to access the contents of the file to be requested, so that the content of the file is not requested for content of the file and is not requested for content of the file, so that the information is exchanged information to exchange information between each other information.

<a id="S724"></a>
**Original · PDF p.103:** (
**English:** (

<a id="S725"></a>
**Original · PDF p.103:** )
**English:** )

<a id="S726"></a>
**Original · PDF p.103:** I
**English:** I

<a id="E269"></a>
**Equation E269 · PDF p.103 · low confidence**

**Original source text:** = 0 (4.7)

![Original equation E269](assets/equations/E269.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E270"></a>
**Equation E270 · PDF p.103 · low confidence**

**Original source text:** W[N]\{dk}; Zk, Xd

![Original equation E270](assets/equations/E270.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S727"></a>
**Original · PDF p.103:** 表示信息泄露为零。对于N = 2 个文件、K = 2 个用户且文件大小均不为零的编码方 案，共有8 个公式需要证明，为清晰起见，下面直接对所有8 个公式逐一展开证明。
**English:** indicates zero information leaks. For N = 2 files, users and coders whose files are not zero in size and size of files, there are 8 formulaes to prove, and for clarity, the following is a direct demonstration of all 8 formulas by each of the 8 formulas. For clarity, the following is a direct demonstration of each of the 8 formulas. For clarity, the following is a clear demonstration of all 8 formulas. For clarity purposes, the following is a direct demonstration of each of the 8 formulas.

<a id="H194"></a>
### 1. 证明I(W1; Z1, X22) = 0:
**English:** 1. ProofI(W1; Z1, X22) = 0:

<a id="S728"></a>
**Original · PDF p.103:** H(W1, Z1, X22) = H(W1, W 1
**English:** H(W1, Z1, X22) = H(W1, W 1

<a id="S729"></a>
**Original · PDF p.103:** 1 ⊕W 1 2 ⊕T2, T1, W2)
**English:** 1 ⊕W 1 2 ⊕T2, T1, W2)

<a id="S730"></a>
**Original · PDF p.103:** = H(W 1
**English:** = H(W 1

<a id="S731"></a>
**Original · PDF p.103:** 1 , W 2 1 , W 1 1 ⊕W 1 2 ⊕T2, T1, W 1 2 , W 2 2 ) 
**English:** 1 , W 2 1 , W 1 ⊕W 1 2 ⊕T2, T1, W 1 2 , W 2 ) 

<a id="S732"></a>
**Original · PDF p.103:** 
**English:** 

<a id="S733"></a>
**Original · PDF p.103:** 
**English:** 

<a id="S734"></a>
**Original · PDF p.103:**   
**English:**   

<a id="S735"></a>
**Original · PDF p.103:** 1 0 0 0 0 0
**English:** 1 0

<a id="S736"></a>
**Original · PDF p.103:** W 1
**English:** W 1

<a id="S737"></a>
**Original · PDF p.103:** 0 1 0 0 0 0
**English:** 0 1 0

<a id="S738"></a>
**Original · PDF p.103:** 1 W 2
**English:** 1 W 2

<a id="S739"></a>
**Original · PDF p.103:** 1 0 1 0 0 1
**English:** 1 0 1

<a id="S740"></a>
**Original · PDF p.103:** 1 W 1
**English:** 1 W 1

<a id="S741"></a>
**Original · PDF p.103:** = H
**English:** = H

<a id="S742"></a>
**Original · PDF p.103:** 0 0 0 0 1 0
**English:** 0 1 0

<a id="S743"></a>
**Original · PDF p.103:** 2 W 2
**English:** 2 W 2

<a id="S744"></a>
**Original · PDF p.103:** 0 0 1 0 0 0          
**English:** 0 1 0          

<a id="S745"></a>
**Original · PDF p.103:** 
**English:** 

<a id="S746"></a>
**Original · PDF p.103:** 
**English:** 

<a id="S747"></a>
**Original · PDF p.103:**            
**English:**            

<a id="S748"></a>
**Original · PDF p.103:** 0 0 0 1 0 0
**English:** 0 1 0

<a id="S749"></a>
**Original · PDF p.103:** 2 T1 T2
**English:** 2 T1 T2

<a id="S750"></a>
**Original · PDF p.103:** 
**English:** 

<a id="S751"></a>
**Original · PDF p.103:** 
**English:** 

<a id="S752"></a>
**Original · PDF p.103:** 
**English:** 

<a id="S753"></a>
**Original · PDF p.103:** 
**English:** 

<a id="S754"></a>
**Original · PDF p.103:** 1 0 0 0 0 0 0 1 0 0 0 0 1 0 1 0 0 1
**English:** 1 0 1

<a id="S755"></a>
**Original · PDF p.103:** = rank
**English:** = rank

<a id="S756"></a>
**Original · PDF p.103:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S757"></a>
**Original · PDF p.103:** 0 0 0 0 1 0 0 0 1 0 0 0          
**English:** 0 1 0          

<a id="S758"></a>
**Original · PDF p.103:** 
**English:** 

<a id="S759"></a>
**Original · PDF p.103:** 
**English:** 

<a id="S760"></a>
**Original · PDF p.103:**          
**English:**          

<a id="S761"></a>
**Original · PDF p.103:** 0 0 0 1 0 0
**English:** 0 1 0


<a id="pdf-page-104"></a>
## PDF page 104

<a id="S762"></a>
**Original · PDF p.104:** = 6 · F
**English:** = 6 · F

<a id="E271"></a>
**Equation E271 · PDF p.104 · low confidence**

**Original source text:** 2 = 3F (4.8)

![Original equation E271](assets/equations/E271.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E272"></a>
**Equation E272 · PDF p.104 · low confidence**

**Original source text:** H(W1) = F (4.9)

![Original equation E272](assets/equations/E272.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S763"></a>
**Original · PDF p.104:** H(Z1, X22) = H(W 1
**English:** H(Z1, X22) = H(W 1

<a id="S764"></a>
**Original · PDF p.104:** 1 ⊕W 1 2 ⊕T2, T1, W2)
**English:** 1 ⊕W 1 2 ⊕T2, T1, W2)

<a id="S765"></a>
**Original · PDF p.104:** = H(W 1
**English:** = H(W 1

<a id="S766"></a>
**Original · PDF p.104:** 1 ⊕W 1 2 ⊕T2, T1, W 1 2 , W 2 2 )
**English:** 1 ⊕W 1 2 ⊕T2, T1, W 1 2 , W 2 )

<a id="S767"></a>
**Original · PDF p.104:**   
**English:**   

<a id="S768"></a>
**Original · PDF p.104:** 
**English:** 

<a id="S769"></a>
**Original · PDF p.104:** W 1 
**English:** W 1 

<a id="S770"></a>
**Original · PDF p.104:** 
**English:** 

<a id="S771"></a>
**Original · PDF p.104:** 1 W 2
**English:** 1 W 2

<a id="S772"></a>
**Original · PDF p.104:** 1 0 1 0 0 1
**English:** 1 0 1

<a id="S773"></a>
**Original · PDF p.104:** 1 W 1
**English:** 1 W 1

<a id="S774"></a>
**Original · PDF p.104:** 0 0 0 0 1 0
**English:** 0 1 0

<a id="S775"></a>
**Original · PDF p.104:** = H
**English:** = H

<a id="S776"></a>
**Original · PDF p.104:** 2 W 2
**English:** 2 W 2

<a id="S777"></a>
**Original · PDF p.104:** 0 0 1 0 0 0
**English:** 0 1 0

<a id="S778"></a>
**Original · PDF p.104:** 
**English:** 

<a id="S779"></a>
**Original · PDF p.104:**  0 0 0 1 0 0
**English:**  0 1 0

<a id="S780"></a>
**Original · PDF p.104:**            
**English:**            

<a id="S781"></a>
**Original · PDF p.104:**          
**English:**          

<a id="S782"></a>
**Original · PDF p.104:** 2 T1 T2
**English:** 2 T1 T2

<a id="S783"></a>
**Original · PDF p.104:**  
**English:**  

<a id="S784"></a>
**Original · PDF p.104:**  
**English:**  

<a id="S785"></a>
**Original · PDF p.104:** 1 0 1 0 0 1 0 0 0 0 1 0
**English:** 1 0

<a id="S786"></a>
**Original · PDF p.104:** = rank
**English:** = rank

<a id="S787"></a>
**Original · PDF p.104:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S788"></a>
**Original · PDF p.104:** 0 0 1 0 0 0      
**English:** 0 1 0      

<a id="S789"></a>
**Original · PDF p.104:**      
**English:**      

<a id="S790"></a>
**Original · PDF p.104:** 0 0 0 1 0 0
**English:** 0 1 0

<a id="S791"></a>
**Original · PDF p.104:** = 4 · F
**English:** = 4 · F

<a id="E273"></a>
**Equation E273 · PDF p.104 · low confidence**

**Original source text:** 2 = 2F (4.10)

![Original equation E273](assets/equations/E273.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S792"></a>
**Original · PDF p.104:** 将式(4.8)、(4.9)、(4.10)结合可以得到互信息
**English:** Inter-information-sharing information can be obtained from the combination of , , , and combined with the combination of , , , , and the combination of for the acquisition of mutual information and information between the two sets of and the combination of , , , and , which together would provide mutual information and access mutual information can be obtained from the combination of the and the combined information of the -X- - - - - - - - , Z

<a id="E274"></a>
**Equation E274 · PDF p.104 · low confidence**

**Original source text:** I(W1; Z1, X22) = H(W1) + H(Z1, X22) −H(W1, Z1, X22) = F + 2F −3F = 0

![Original equation E274](assets/equations/E274.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H195"></a>
### 2. 证明I(W1; Z2, X22) = 0:
**English:** 2. ProofI(W1; Z2, X22) = 0:

<a id="S793"></a>
**Original · PDF p.104:** H(W1, Z2, X22) = H(W1, W 2
**English:** H(W1, Z2, X22) = H(W1, W 2

<a id="S794"></a>
**Original · PDF p.104:** 1 ⊕W 2 2 ⊕T1, T2, W2)
**English:** 1 ⊕W 2 ⊕T1, T2, W2)

<a id="S795"></a>
**Original · PDF p.104:** = H(W 1
**English:** = H(W 1

<a id="S796"></a>
**Original · PDF p.104:** 1 , W 2 1 , W 2 1 ⊕W 2 2 ⊕T1, T2, W 1 2 , W 2 2 ) 
**English:** 1 , W 2 1 , W 2 1 ⊕W 2 ⊕T1, T2, W 1 2 , W 2 ) 

<a id="S797"></a>
**Original · PDF p.104:** 
**English:** 

<a id="S798"></a>
**Original · PDF p.104:** 
**English:** 

<a id="S799"></a>
**Original · PDF p.104:**   
**English:**   

<a id="S800"></a>
**Original · PDF p.104:** 1 0 0 0 0 0
**English:** 1 0

<a id="S801"></a>
**Original · PDF p.104:** W 1
**English:** W 1

<a id="S802"></a>
**Original · PDF p.104:** 0 1 0 0 0 0
**English:** 0 1 0

<a id="S803"></a>
**Original · PDF p.104:** 1 W 2
**English:** 1 W 2

<a id="S804"></a>
**Original · PDF p.104:** 0 1 0 1 1 0
**English:** 0 1 0

<a id="S805"></a>
**Original · PDF p.104:** 1 W 1
**English:** 1 W 1

<a id="S806"></a>
**Original · PDF p.104:** = H
**English:** = H

<a id="S807"></a>
**Original · PDF p.104:** 0 0 0 0 0 1
**English:** 0 1

<a id="S808"></a>
**Original · PDF p.104:** 2 W 2
**English:** 2 W 2

<a id="S809"></a>
**Original · PDF p.104:** 0 0 1 0 0 0          
**English:** 0 1 0          

<a id="S810"></a>
**Original · PDF p.104:** 
**English:** 

<a id="S811"></a>
**Original · PDF p.104:** 
**English:** 

<a id="S812"></a>
**Original · PDF p.104:**            
**English:**            

<a id="S813"></a>
**Original · PDF p.104:** 0 0 0 1 0 0
**English:** 0 1 0

<a id="S814"></a>
**Original · PDF p.104:** 2 T1 T2
**English:** 2 T1 T2


<a id="pdf-page-105"></a>
## PDF page 105

<a id="H196"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="S815"></a>
**Original · PDF p.105:** 
**English:** 

<a id="S816"></a>
**Original · PDF p.105:** 
**English:** 

<a id="S817"></a>
**Original · PDF p.105:** 
**English:** 

<a id="S818"></a>
**Original · PDF p.105:** 
**English:** 

<a id="S819"></a>
**Original · PDF p.105:** 1 0 0 0 0 0 0 1 0 0 0 0 0 1 0 1 1 0
**English:** 1 0

<a id="S820"></a>
**Original · PDF p.105:** = rank
**English:** = rank

<a id="S821"></a>
**Original · PDF p.105:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S822"></a>
**Original · PDF p.105:** 0 0 0 0 0 1 0 0 1 0 0 0           
**English:** 0 1 0           

<a id="S823"></a>
**Original · PDF p.105:**           
**English:**           

<a id="S824"></a>
**Original · PDF p.105:** 0 0 0 1 0 0
**English:** 0 1 0

<a id="S825"></a>
**Original · PDF p.105:** = 6 · F
**English:** = 6 · F

<a id="E275"></a>
**Equation E275 · PDF p.105 · low confidence**

**Original source text:** 2 = 3F (4.11)

![Original equation E275](assets/equations/E275.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E276"></a>
**Equation E276 · PDF p.105 · low confidence**

**Original source text:** H(W1) = F (4.12)

![Original equation E276](assets/equations/E276.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S826"></a>
**Original · PDF p.105:** H(Z2, X22) = H(W 2
**English:** H(Z2, X22) = H(W 2

<a id="S827"></a>
**Original · PDF p.105:** 1 ⊕W 2 2 ⊕T1, T2, W2)
**English:** 1 ⊕W 2 ⊕T1, T2, W2)

<a id="S828"></a>
**Original · PDF p.105:** = H(W 2
**English:** = H(W 2

<a id="S829"></a>
**Original · PDF p.105:** 1 ⊕W 2 2 ⊕T1, T2, W 1 2 , W 2 2 )
**English:** 1 ⊕W 2 ⊕T1, T2, W 1 2 , W 2 )

<a id="S830"></a>
**Original · PDF p.105:** 
**English:** 

<a id="S831"></a>
**Original · PDF p.105:** 
**English:** 

<a id="S832"></a>
**Original · PDF p.105:**   W 1
**English:**   W 1

<a id="S833"></a>
**Original · PDF p.105:** 
**English:** 

<a id="S834"></a>
**Original · PDF p.105:** 
**English:** 

<a id="S835"></a>
**Original · PDF p.105:** 0 1 0 1 1 0
**English:** 0 1 0

<a id="S836"></a>
**Original · PDF p.105:** 1 W 2
**English:** 1 W 2

<a id="S837"></a>
**Original · PDF p.105:** 0 0 0 0 0 1
**English:** 0 1

<a id="S838"></a>
**Original · PDF p.105:** 1 W 1
**English:** 1 W 1

<a id="S839"></a>
**Original · PDF p.105:** = H
**English:** = H

<a id="S840"></a>
**Original · PDF p.105:** 0 0 1 0 0 0
**English:** 0 1 0

<a id="S841"></a>
**Original · PDF p.105:** 2 W 2
**English:** 2 W 2

<a id="S842"></a>
**Original · PDF p.105:** 
**English:** 

<a id="S843"></a>
**Original · PDF p.105:** 
**English:** 

<a id="S844"></a>
**Original · PDF p.105:** 0 0 0 1 0 0          
**English:** 0 1 0          

<a id="S845"></a>
**Original · PDF p.105:**             2 T1 T2
**English:**             2 T1 T2

<a id="S846"></a>
**Original · PDF p.105:**  
**English:**  

<a id="S847"></a>
**Original · PDF p.105:**  
**English:**  

<a id="S848"></a>
**Original · PDF p.105:** 0 1 0 1 1 0 0 0 0 0 0 1
**English:** 0 1

<a id="S849"></a>
**Original · PDF p.105:** = rank
**English:** = rank

<a id="S850"></a>
**Original · PDF p.105:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S851"></a>
**Original · PDF p.105:** 0 0 1 0 0 0      
**English:** 0 1 0      

<a id="S852"></a>
**Original · PDF p.105:**      
**English:**      

<a id="S853"></a>
**Original · PDF p.105:** 0 0 0 1 0 0
**English:** 0 1 0

<a id="S854"></a>
**Original · PDF p.105:** = 4 · F
**English:** = 4 · F

<a id="E277"></a>
**Equation E277 · PDF p.105 · low confidence**

**Original source text:** 2 = 2F (4.13)

![Original equation E277](assets/equations/E277.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S855"></a>
**Original · PDF p.105:** 将式(4.11)、(4.12)、(4.13)结合可以得到互信息
**English:** Inter-information-sharing information can be obtained from the combination of , , , and combined with the combination of , , , , and the combination of for the acquisition of mutual information and information between the two sets of and the combination of , , , and , which together would provide mutual information and access mutual information can be obtained from the combination of the and the combined information of the -X- - - - - - - - , Z

<a id="E278"></a>
**Equation E278 · PDF p.105 · low confidence**

**Original source text:** I(W1; Z2, X22) = H(W1) + H(Z2, X22) −H(W1, Z2, X22) = F + 2F −3F = 0

![Original equation E278](assets/equations/E278.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H197"></a>
### 3. 证明I(W2; Z1, X11) = 0:
**English:** 3. ProofI(W2; Z1, X11) = 0:

<a id="S856"></a>
**Original · PDF p.105:** H(W2, Z1, X11) = H(W2, W 1
**English:** H(W2, Z1, X11) = H(W2, W 1

<a id="S857"></a>
**Original · PDF p.105:** 1 ⊕W 1 2 ⊕T2, T1, W1)
**English:** 1 ⊕W 1 2 ⊕T2, T1, W1)

<a id="S858"></a>
**Original · PDF p.105:** = H(W 1
**English:** = H(W 1

<a id="S859"></a>
**Original · PDF p.105:** 2 , W 2 2 , W 1 1 ⊕W 1 2 ⊕T2, T1, W 1 1 , W 2 1 )
**English:** 2 , W 2 , W 1 ⊕W 1 2 ⊕T2, T1, W 1 , W 2 1 )


<a id="pdf-page-106"></a>
## PDF page 106

<a id="S860"></a>
**Original · PDF p.106:** 
**English:** 

<a id="S861"></a>
**Original · PDF p.106:** 
**English:** 

<a id="S862"></a>
**Original · PDF p.106:** 
**English:** 

<a id="S863"></a>
**Original · PDF p.106:** 
**English:** 

<a id="S864"></a>
**Original · PDF p.106:**  
**English:**  

<a id="S865"></a>
**Original · PDF p.106:** 0 0 1 0 0 0
**English:** 0 1 0

<a id="S866"></a>
**Original · PDF p.106:** W 1
**English:** W 1

<a id="S867"></a>
**Original · PDF p.106:** 0 0 0 1 0 0
**English:** 0 1 0

<a id="S868"></a>
**Original · PDF p.106:** 1 W 2
**English:** 1 W 2

<a id="S869"></a>
**Original · PDF p.106:** 1 0 1 0 0 1
**English:** 1 0 1

<a id="S870"></a>
**Original · PDF p.106:** 1 W 1
**English:** 1 W 1

<a id="S871"></a>
**Original · PDF p.106:** = H
**English:** = H

<a id="S872"></a>
**Original · PDF p.106:** 0 0 0 0 1 0
**English:** 0 1 0

<a id="S873"></a>
**Original · PDF p.106:** 2 W 2
**English:** 2 W 2

<a id="S874"></a>
**Original · PDF p.106:** 1 0 0 0 0 0           
**English:** 1 0           

<a id="S875"></a>
**Original · PDF p.106:**  
**English:**  

<a id="S876"></a>
**Original · PDF p.106:**           
**English:**           

<a id="S877"></a>
**Original · PDF p.106:** 0 1 0 0 0 0
**English:** 0 1 0

<a id="S878"></a>
**Original · PDF p.106:** 2 T1 T2  
**English:** 2 T1 T2  

<a id="S879"></a>
**Original · PDF p.106:**   0 0 1 0 0 0 0 0 0 1 0 0 1 0 1 0 0 1
**English:**   0 1

<a id="S880"></a>
**Original · PDF p.106:** = rank
**English:** = rank

<a id="S881"></a>
**Original · PDF p.106:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S882"></a>
**Original · PDF p.106:** 0 0 0 0 1 0 1 0 0 0 0 0
**English:** 0 1 0

<a id="S883"></a>
**Original · PDF p.106:**           
**English:**           

<a id="S884"></a>
**Original · PDF p.106:**            0 1 0 0 0 0
**English:**            0 1 0

<a id="S885"></a>
**Original · PDF p.106:** = 6 · F
**English:** = 6 · F

<a id="E279"></a>
**Equation E279 · PDF p.106 · low confidence**

**Original source text:** 2 = 3F (4.14)

![Original equation E279](assets/equations/E279.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E280"></a>
**Equation E280 · PDF p.106 · low confidence**

**Original source text:** H(W2) = F (4.15)

![Original equation E280](assets/equations/E280.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S886"></a>
**Original · PDF p.106:** H(Z1, X11) = H(W 1
**English:** H(Z1, X11) = H(W 1

<a id="S887"></a>
**Original · PDF p.106:** 1 ⊕W 1 2 ⊕T2, T1, W1)
**English:** 1 ⊕W 1 2 ⊕T2, T1, W1)

<a id="S888"></a>
**Original · PDF p.106:** = H(W 1
**English:** = H(W 1

<a id="S889"></a>
**Original · PDF p.106:** 1 ⊕W 1 2 ⊕T2, T1, W 1 1 , W 2 1 ) 
**English:** 1 ⊕W 1 2 ⊕T2, T1, W 1 , W 2 1 ) 

<a id="S890"></a>
**Original · PDF p.106:**    W 1
**English:**    W 1

<a id="S891"></a>
**Original · PDF p.106:** 
**English:** 

<a id="S892"></a>
**Original · PDF p.106:** 
**English:** 

<a id="S893"></a>
**Original · PDF p.106:** 1 0 1 0 0 1
**English:** 1 0 1

<a id="S894"></a>
**Original · PDF p.106:** 1 W 2
**English:** 1 W 2

<a id="S895"></a>
**Original · PDF p.106:** 0 0 0 0 1 0
**English:** 0 1 0

<a id="S896"></a>
**Original · PDF p.106:** 1 W 1
**English:** 1 W 1

<a id="S897"></a>
**Original · PDF p.106:** = H
**English:** = H

<a id="S898"></a>
**Original · PDF p.106:** 1 0 0 0 0 0
**English:** 1 0

<a id="S899"></a>
**Original · PDF p.106:** 2 W 2
**English:** 2 W 2

<a id="S900"></a>
**Original · PDF p.106:** 
**English:** 

<a id="S901"></a>
**Original · PDF p.106:** 
**English:** 

<a id="S902"></a>
**Original · PDF p.106:** 0 1 0 0 0 0
**English:** 0 1 0

<a id="S903"></a>
**Original · PDF p.106:**            
**English:**            

<a id="S904"></a>
**Original · PDF p.106:**          
**English:**          

<a id="S905"></a>
**Original · PDF p.106:** 2 T1 T2  
**English:** 2 T1 T2  

<a id="S906"></a>
**Original · PDF p.106:**   1 0 1 0 0 1 0 0 0 0 1 0
**English:**   1 0

<a id="S907"></a>
**Original · PDF p.106:** = rank
**English:** = rank

<a id="S908"></a>
**Original · PDF p.106:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S909"></a>
**Original · PDF p.106:** 1 0 0 0 0 0
**English:** 1 0

<a id="S910"></a>
**Original · PDF p.106:**      
**English:**      

<a id="S911"></a>
**Original · PDF p.106:**       0 1 0 0 0 0
**English:**       0 1 0

<a id="S912"></a>
**Original · PDF p.106:** = 4 · F
**English:** = 4 · F

<a id="E281"></a>
**Equation E281 · PDF p.106 · low confidence**

**Original source text:** 2 = 2F (4.16)

![Original equation E281](assets/equations/E281.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S913"></a>
**Original · PDF p.106:** 将式(4.14)、(4.15)、(4.16)结合可以得到互信息
**English:** Inter-information-sharing information can be obtained from the combination of , , , and combined with the combination of , , , , and the combination of for the acquisition of mutual information and information between the two sets of and the combination of , , , and , which together would provide mutual information and access mutual information can be obtained from the combination of the and the combined information of the -X- - - - - - - - , Z

<a id="E282"></a>
**Equation E282 · PDF p.106 · low confidence**

**Original source text:** I(W2; Z1, X11) = H(W2) + H(Z1, X11) −H(W2, Z1, X11) = F + 2F −3F = 0

![Original equation E282](assets/equations/E282.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-107"></a>
## PDF page 107

<a id="H198"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="H199"></a>
### 4. 证明I(W2; Z2, X11) = 0:
**English:** 4. ProofI(W2; Z2, X11) = 0:

<a id="S914"></a>
**Original · PDF p.107:** H(W2, Z2, X11) = H(W2, W 2
**English:** H(W2, Z2, X11) = H(W2, W 2

<a id="S915"></a>
**Original · PDF p.107:** 1 ⊕W 2 2 ⊕T1, T2, W1)
**English:** 1 ⊕W 2 ⊕T1, T2, W1)

<a id="S916"></a>
**Original · PDF p.107:** = H(W 1
**English:** = H(W 1

<a id="S917"></a>
**Original · PDF p.107:** 2 , W 2 2 , W 2 1 ⊕W 2 2 ⊕T1, T2, W 1 1 , W 2 1 )
**English:** 2 , W 2 , W 2 1 ⊕W 2 ⊕T1, T2, W 1 , W 2 1 )

<a id="S918"></a>
**Original · PDF p.107:**    
**English:**    

<a id="S919"></a>
**Original · PDF p.107:**  
**English:**  

<a id="S920"></a>
**Original · PDF p.107:** W 1
**English:** W 1

<a id="S921"></a>
**Original · PDF p.107:** 0 0 1 0 0 0
**English:** 0 1 0

<a id="S922"></a>
**Original · PDF p.107:** 1 W 2
**English:** 1 W 2

<a id="S923"></a>
**Original · PDF p.107:** 0 0 0 1 0 0
**English:** 0 1 0

<a id="S924"></a>
**Original · PDF p.107:** 1 W 1
**English:** 1 W 1

<a id="S925"></a>
**Original · PDF p.107:** 0 1 0 1 1 0
**English:** 0 1 0

<a id="S926"></a>
**Original · PDF p.107:** = H
**English:** = H

<a id="S927"></a>
**Original · PDF p.107:** 2 W 2
**English:** 2 W 2

<a id="S928"></a>
**Original · PDF p.107:** 0 0 0 0 0 1 1 0 0 0 0 0
**English:** 0 1 0

<a id="S929"></a>
**Original · PDF p.107:**            
**English:**            

<a id="S930"></a>
**Original · PDF p.107:** 
**English:** 

<a id="S931"></a>
**Original · PDF p.107:** 
**English:** 

<a id="S932"></a>
**Original · PDF p.107:**           0 1 0 0 0 0
**English:**           0 1 0

<a id="S933"></a>
**Original · PDF p.107:** 2 T1 T2
**English:** 2 T1 T2

<a id="S934"></a>
**Original · PDF p.107:**  
**English:**  

<a id="S935"></a>
**Original · PDF p.107:**  
**English:**  

<a id="S936"></a>
**Original · PDF p.107:** 0 0 1 0 0 0 0 0 0 1 0 0 0 1 0 1 1 0
**English:** 0 1 0

<a id="S937"></a>
**Original · PDF p.107:** = rank
**English:** = rank

<a id="S938"></a>
**Original · PDF p.107:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S939"></a>
**Original · PDF p.107:** 0 0 0 0 0 1 1 0 0 0 0 0           
**English:** 0 1 0           

<a id="S940"></a>
**Original · PDF p.107:**           
**English:**           

<a id="S941"></a>
**Original · PDF p.107:** 0 1 0 0 0 0
**English:** 0 1 0

<a id="S942"></a>
**Original · PDF p.107:** = 6 · F
**English:** = 6 · F

<a id="E283"></a>
**Equation E283 · PDF p.107 · low confidence**

**Original source text:** 2 = 3F (4.17)

![Original equation E283](assets/equations/E283.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E284"></a>
**Equation E284 · PDF p.107 · low confidence**

**Original source text:** H(W2) = F (4.18)

![Original equation E284](assets/equations/E284.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S943"></a>
**Original · PDF p.107:** H(Z2, X11) = H(W 2
**English:** H(Z2, X11) = H(W 2

<a id="S944"></a>
**Original · PDF p.107:** 1 ⊕W 2 2 ⊕T1, T2, W1)
**English:** 1 ⊕W 2 ⊕T1, T2, W1)

<a id="S945"></a>
**Original · PDF p.107:** = H(W 2
**English:** = H(W 2

<a id="S946"></a>
**Original · PDF p.107:** 1 ⊕W 2 2 ⊕T1, T2, W 1 1 , W 2 1 ) 
**English:** 1 ⊕W 2 ⊕T1, T2, W 1 , W 2 1 ) 

<a id="S947"></a>
**Original · PDF p.107:**    W 1 
**English:**    W 1 

<a id="S948"></a>
**Original · PDF p.107:**  0 1 0 1 1 0
**English:**  0 1 0

<a id="S949"></a>
**Original · PDF p.107:** 1 W 2
**English:** 1 W 2

<a id="S950"></a>
**Original · PDF p.107:** 0 0 0 0 0 1
**English:** 0 1

<a id="S951"></a>
**Original · PDF p.107:** 1 W 1
**English:** 1 W 1

<a id="S952"></a>
**Original · PDF p.107:** = H
**English:** = H

<a id="S953"></a>
**Original · PDF p.107:** 1 0 0 0 0 0
**English:** 1 0

<a id="S954"></a>
**Original · PDF p.107:** 2 W 2 
**English:** 2 W 2 

<a id="S955"></a>
**Original · PDF p.107:**  0 1 0 0 0 0          
**English:**  0 1 0          

<a id="S956"></a>
**Original · PDF p.107:**             2 T1 T2  
**English:**             2 T1 T2  

<a id="S957"></a>
**Original · PDF p.107:**   0 1 0 1 1 0 0 0 0 0 0 1
**English:**   0 1

<a id="S958"></a>
**Original · PDF p.107:** = rank
**English:** = rank

<a id="S959"></a>
**Original · PDF p.107:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S960"></a>
**Original · PDF p.107:** 1 0 0 0 0 0
**English:** 1 0

<a id="S961"></a>
**Original · PDF p.107:**      
**English:**      

<a id="S962"></a>
**Original · PDF p.107:**       0 1 0 0 0 0
**English:**       0 1 0


<a id="pdf-page-108"></a>
## PDF page 108

<a id="S963"></a>
**Original · PDF p.108:** = 4 · F
**English:** = 4 · F

<a id="E285"></a>
**Equation E285 · PDF p.108 · low confidence**

**Original source text:** 2 = 2F (4.19)

![Original equation E285](assets/equations/E285.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S964"></a>
**Original · PDF p.108:** 将式(4.17)、(4.18)、(4.19)结合可以得到互信息
**English:** Inter-information-sharing information can be obtained from the combination of , , , and combined with the combination of , , , , and the combination of for the acquisition of mutual information and information between the two sets of and the combination of , , , and , which together would provide mutual information and access mutual information can be obtained from the combination of the and the combined information of the -X- - - - - - - - , Z

<a id="E286"></a>
**Equation E286 · PDF p.108 · low confidence**

**Original source text:** I(W2; Z2, X11) = H(W2) + H(Z2, X11) −H(W2, Z2, X11) = F + 2F −3F = 0

![Original equation E286](assets/equations/E286.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H200"></a>
### 5. 证明I(W2; Z1, X12) = 0:
**English:** 5. ProofI(W2; Z1, X12) = 0:

<a id="S965"></a>
**Original · PDF p.108:** H(W2, Z1, X12) = H(W2, W 1
**English:** H(W2, Z1, X12) = H(W2, W 1

<a id="S966"></a>
**Original · PDF p.108:** 1 ⊕W 1 2 ⊕T2, T1, W 2 1 ⊕T1, W 1 2 ⊕T2)
**English:** 1 ⊕W 1 2 ⊕T2, T1, W 2 1 ⊕T1, W 1 2 ⊕T2)

<a id="S967"></a>
**Original · PDF p.108:** = H(W 1
**English:** = H(W 1

<a id="S968"></a>
**Original · PDF p.108:** 2 , W 2 2 , W 1 1 ⊕W 1 2 ⊕T2, T1, W 2 1 ⊕T1, W 1 2 ⊕T2) 
**English:** 2 , W 2 , W 1 ⊕W 1 2 ⊕T2, T1, W 2 1 ⊕T1, W 1 2 ⊕T2) 

<a id="S969"></a>
**Original · PDF p.108:**  
**English:**  

<a id="S970"></a>
**Original · PDF p.108:**  
**English:**  

<a id="S971"></a>
**Original · PDF p.108:**  0 0 1 0 0 0
**English:**  0 1 0

<a id="S972"></a>
**Original · PDF p.108:** W 1
**English:** W 1

<a id="S973"></a>
**Original · PDF p.108:** 0 0 0 1 0 0
**English:** 0 1 0

<a id="S974"></a>
**Original · PDF p.108:** 1 W 2
**English:** 1 W 2

<a id="S975"></a>
**Original · PDF p.108:** 1 0 1 0 0 1
**English:** 1 0 1

<a id="S976"></a>
**Original · PDF p.108:** 1 W 1
**English:** 1 W 1

<a id="S977"></a>
**Original · PDF p.108:** = H
**English:** = H

<a id="S978"></a>
**Original · PDF p.108:** 0 0 0 0 1 0
**English:** 0 1 0

<a id="S979"></a>
**Original · PDF p.108:** 2 W 2
**English:** 2 W 2

<a id="S980"></a>
**Original · PDF p.108:** 0 1 0 0 1 0           
**English:** 0 1 0           

<a id="S981"></a>
**Original · PDF p.108:**  
**English:**  

<a id="S982"></a>
**Original · PDF p.108:**           
**English:**           

<a id="S983"></a>
**Original · PDF p.108:** 0 0 1 0 0 1
**English:** 0 1

<a id="S984"></a>
**Original · PDF p.108:** 2 T1 T2
**English:** 2 T1 T2

<a id="S985"></a>
**Original · PDF p.108:**  
**English:**  

<a id="S986"></a>
**Original · PDF p.108:**  
**English:**  

<a id="S987"></a>
**Original · PDF p.108:** 0 0 1 0 0 0 0 0 0 1 0 0 1 0 1 0 0 1
**English:** 0 1

<a id="S988"></a>
**Original · PDF p.108:** = rank
**English:** = rank

<a id="S989"></a>
**Original · PDF p.108:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S990"></a>
**Original · PDF p.108:** 0 0 0 0 1 0 0 1 0 0 1 0           
**English:** 0 1 0           

<a id="S991"></a>
**Original · PDF p.108:**           
**English:**           

<a id="S992"></a>
**Original · PDF p.108:** 0 0 1 0 0 1
**English:** 0 1

<a id="S993"></a>
**Original · PDF p.108:** = 6 · F
**English:** = 6 · F

<a id="E287"></a>
**Equation E287 · PDF p.108 · low confidence**

**Original source text:** 2 = 3F (4.20)

![Original equation E287](assets/equations/E287.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E288"></a>
**Equation E288 · PDF p.108 · low confidence**

**Original source text:** H(W2) = F (4.21)

![Original equation E288](assets/equations/E288.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S994"></a>
**Original · PDF p.108:** H(Z1, X12) = H(W 1
**English:** H(Z1, X12) = H(W 1

<a id="S995"></a>
**Original · PDF p.108:** 1 ⊕W 1 2 ⊕T2, T1, W 2 1 ⊕T1, W 1 2 ⊕T2) 
**English:** 1 ⊕W 1 2 ⊕T2, T1, W 2 1 ⊕T1, W 1 2 ⊕T2) 

<a id="S996"></a>
**Original · PDF p.108:**    W 1 
**English:**    W 1 

<a id="S997"></a>
**Original · PDF p.108:**  1 0 1 0 0 1
**English:**  1 0 1

<a id="S998"></a>
**Original · PDF p.108:** 1 W 2
**English:** 1 W 2

<a id="S999"></a>
**Original · PDF p.108:** 0 0 0 0 1 0
**English:** 0 1 0

<a id="S1000"></a>
**Original · PDF p.108:** 1 W 1
**English:** 1 W 1

<a id="S1001"></a>
**Original · PDF p.108:** = H
**English:** = H

<a id="S1002"></a>
**Original · PDF p.108:** 0 1 0 0 1 0
**English:** 0 1 0

<a id="S1003"></a>
**Original · PDF p.108:** 2 W 2 
**English:** 2 W 2 

<a id="S1004"></a>
**Original · PDF p.108:**  0 0 1 0 0 1          
**English:**  0 1          

<a id="S1005"></a>
**Original · PDF p.108:**             2 T1 T2
**English:**             2 T1 T2


<a id="pdf-page-109"></a>
## PDF page 109

<a id="H201"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="S1006"></a>
**Original · PDF p.109:**  
**English:**  

<a id="S1007"></a>
**Original · PDF p.109:**  
**English:**  

<a id="S1008"></a>
**Original · PDF p.109:** 1 0 1 0 0 1 0 0 0 0 1 0
**English:** 1 0

<a id="S1009"></a>
**Original · PDF p.109:** = rank
**English:** = rank

<a id="S1010"></a>
**Original · PDF p.109:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S1011"></a>
**Original · PDF p.109:** 0 1 0 0 1 0
**English:** 0 1 0

<a id="S1012"></a>
**Original · PDF p.109:**      
**English:**      

<a id="S1013"></a>
**Original · PDF p.109:**       0 0 1 0 0 1
**English:**       0 1

<a id="S1014"></a>
**Original · PDF p.109:** = 4 · F
**English:** = 4 · F

<a id="E289"></a>
**Equation E289 · PDF p.109 · low confidence**

**Original source text:** 2 = 2F (4.22)

![Original equation E289](assets/equations/E289.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1015"></a>
**Original · PDF p.109:** 将式(4.20)、(4.21)、(4.22)结合可以得到互信息
**English:** Inter-information-sharing information can be obtained from the combination of , , , and combined with the combination of , , , , and the combination of for the acquisition of mutual information and information between the two sets of and the combination of , , , and , which together would provide mutual information and access mutual information can be obtained from the combination of the and the combined information of the -X- - - - - - - - , Z

<a id="E290"></a>
**Equation E290 · PDF p.109 · low confidence**

**Original source text:** I(W2; Z1, X12) = H(W2) + H(Z1, X12) −H(W2, Z1, X12) = F + 2F −3F = 0

![Original equation E290](assets/equations/E290.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H202"></a>
### 6. 证明I(W1; Z2, X12) = 0:
**English:** 6. ProofI(W1; Z2, X12) = 0:

<a id="S1016"></a>
**Original · PDF p.109:** H(W1, Z2, X12) = H(W1, W 2
**English:** H(W1, Z2, X12) = H(W1, W 2

<a id="S1017"></a>
**Original · PDF p.109:** 1 ⊕W 2 2 ⊕T1, T2, W 2 1 ⊕T1, W 1 2 ⊕T2)
**English:** 1 ⊕W 2 ⊕T1, T2, W 2 1 ⊕T1, W 1 2 ⊕T2)

<a id="S1018"></a>
**Original · PDF p.109:** = H(W 1
**English:** = H(W 1

<a id="S1019"></a>
**Original · PDF p.109:** 1 , W 2 1 , W 2 1 ⊕W 2 2 ⊕T1, T2, W 2 1 ⊕T1, W 1 2 ⊕T2)  
**English:** 1 , W 2 1 , W 2 1 ⊕W 2 ⊕T1, T2, W 2 1 ⊕T1, W 1 2 ⊕T2)  

<a id="S1020"></a>
**Original · PDF p.109:**  
**English:**  

<a id="S1021"></a>
**Original · PDF p.109:**  
**English:**  

<a id="S1022"></a>
**Original · PDF p.109:** 1 0 0 0 0 0
**English:** 1 0

<a id="S1023"></a>
**Original · PDF p.109:** W 1
**English:** W 1

<a id="S1024"></a>
**Original · PDF p.109:** 0 1 0 0 0 0
**English:** 0 1 0

<a id="S1025"></a>
**Original · PDF p.109:** 1 W 2
**English:** 1 W 2

<a id="S1026"></a>
**Original · PDF p.109:** 0 1 0 1 1 0
**English:** 0 1 0

<a id="S1027"></a>
**Original · PDF p.109:** 1 W 1
**English:** 1 W 1

<a id="S1028"></a>
**Original · PDF p.109:** = H
**English:** = H

<a id="S1029"></a>
**Original · PDF p.109:** 0 0 0 0 0 1
**English:** 0 1

<a id="S1030"></a>
**Original · PDF p.109:** 2 W 2
**English:** 2 W 2

<a id="S1031"></a>
**Original · PDF p.109:** 0 1 0 0 1 0           
**English:** 0 1 0           

<a id="S1032"></a>
**Original · PDF p.109:**  
**English:**  

<a id="S1033"></a>
**Original · PDF p.109:**           
**English:**           

<a id="S1034"></a>
**Original · PDF p.109:** 0 0 1 0 0 1
**English:** 0 1

<a id="S1035"></a>
**Original · PDF p.109:** 2 T1 T2
**English:** 2 T1 T2

<a id="S1036"></a>
**Original · PDF p.109:**  
**English:**  

<a id="S1037"></a>
**Original · PDF p.109:**  
**English:**  

<a id="S1038"></a>
**Original · PDF p.109:** 1 0 0 0 0 0 0 1 0 0 0 0 0 1 0 1 1 0
**English:** 1 0

<a id="S1039"></a>
**Original · PDF p.109:** = rank
**English:** = rank

<a id="S1040"></a>
**Original · PDF p.109:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S1041"></a>
**Original · PDF p.109:** 0 0 0 0 0 1 0 1 0 0 1 0          
**English:** 0 1 0          

<a id="S1042"></a>
**Original · PDF p.109:** 
**English:** 

<a id="S1043"></a>
**Original · PDF p.109:** 
**English:** 

<a id="S1044"></a>
**Original · PDF p.109:**          
**English:**          

<a id="S1045"></a>
**Original · PDF p.109:** 0 0 1 0 0 1
**English:** 0 1

<a id="S1046"></a>
**Original · PDF p.109:** = 6 · F
**English:** = 6 · F

<a id="E291"></a>
**Equation E291 · PDF p.109 · low confidence**

**Original source text:** 2 = 3F (4.23)

![Original equation E291](assets/equations/E291.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E292"></a>
**Equation E292 · PDF p.109 · low confidence**

**Original source text:** H(W1) = F (4.24)

![Original equation E292](assets/equations/E292.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1047"></a>
**Original · PDF p.109:** H(Z2, X12) = H(W 2
**English:** H(Z2, X12) = H(W 2

<a id="S1048"></a>
**Original · PDF p.109:** 1 ⊕W 2 2 ⊕T1, T2, W 2 1 ⊕T1, W 1 2 ⊕T2)
**English:** 1 ⊕W 2 ⊕T1, T2, W 2 1 ⊕T1, W 1 2 ⊕T2)


<a id="pdf-page-110"></a>
## PDF page 110

<a id="S1049"></a>
**Original · PDF p.110:** 
**English:** 

<a id="S1050"></a>
**Original · PDF p.110:** 
**English:** 

<a id="S1051"></a>
**Original · PDF p.110:**   W 1
**English:**   W 1

<a id="S1052"></a>
**Original · PDF p.110:** 
**English:** 

<a id="S1053"></a>
**Original · PDF p.110:** 
**English:** 

<a id="S1054"></a>
**Original · PDF p.110:** 0 1 0 1 1 0
**English:** 0 1 0

<a id="S1055"></a>
**Original · PDF p.110:** 1 W 2
**English:** 1 W 2

<a id="S1056"></a>
**Original · PDF p.110:** 0 0 0 0 0 1
**English:** 0 1

<a id="S1057"></a>
**Original · PDF p.110:** 1 W 1
**English:** 1 W 1

<a id="S1058"></a>
**Original · PDF p.110:** = H
**English:** = H

<a id="S1059"></a>
**Original · PDF p.110:** 0 1 0 0 1 0
**English:** 0 1 0

<a id="S1060"></a>
**Original · PDF p.110:** 2 W 2 
**English:** 2 W 2 

<a id="S1061"></a>
**Original · PDF p.110:**  0 0 1 0 0 1          
**English:**  0 1          

<a id="S1062"></a>
**Original · PDF p.110:**             2 T1 T2  
**English:**             2 T1 T2  

<a id="S1063"></a>
**Original · PDF p.110:**   0 1 0 1 1 0 0 0 0 0 0 1
**English:**   0 1

<a id="S1064"></a>
**Original · PDF p.110:** = rank
**English:** = rank

<a id="S1065"></a>
**Original · PDF p.110:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S1066"></a>
**Original · PDF p.110:** 0 1 0 0 1 0
**English:** 0 1 0

<a id="S1067"></a>
**Original · PDF p.110:**      
**English:**      

<a id="S1068"></a>
**Original · PDF p.110:**       0 0 1 0 0 1
**English:**       0 1

<a id="S1069"></a>
**Original · PDF p.110:** = 4 · F
**English:** = 4 · F

<a id="E293"></a>
**Equation E293 · PDF p.110 · low confidence**

**Original source text:** 2 = 2F (4.25)

![Original equation E293](assets/equations/E293.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1070"></a>
**Original · PDF p.110:** 将式(4.23)、(4.24)、(4.25)结合可以得到互信息
**English:** Inter-information-sharing information can be obtained from the combination of , , , and combined with the combination of , , , , and the combination of for the acquisition of mutual information and information between the two sets of and the combination of , , , and , which together would provide mutual information and access mutual information can be obtained from the combination of the and the combined information of the -X- - - - - - - - , Z

<a id="E294"></a>
**Equation E294 · PDF p.110 · low confidence**

**Original source text:** I(W1; Z2, X12) = H(W1) + H(Z2, X12) −H(W1, Z2, X12) = F + 2F −3F = 0

![Original equation E294](assets/equations/E294.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H203"></a>
### 7. 证明I(W1; Z1, X21) = 0:
**English:** 7. ProofI(W1; Z1, X21) = 0:

<a id="S1071"></a>
**Original · PDF p.110:** H(W1, Z1, X21) = H(W1, W 1
**English:** H(W1, Z1, X21) = H(W1, W 1

<a id="S1072"></a>
**Original · PDF p.110:** 1 ⊕W 1 2 ⊕T2, T1, W 1 1 ⊕T2, W 2 2 ⊕T1)
**English:** 1 ⊕W 1 2 ⊕T2, T1, W 1 ⊕T2, W 2 ⊕T1)

<a id="S1073"></a>
**Original · PDF p.110:** = H(W 1
**English:** = H(W 1

<a id="S1074"></a>
**Original · PDF p.110:** 1 , W 2 1 , W 1 1 ⊕W 1 2 ⊕T2, T1, W 1 1 ⊕T2, W 2 2 ⊕T1)  
**English:** 1 , W 2 1 , W 1 ⊕W 1 2 ⊕T2, T1, W 1 ⊕T2, W 2 ⊕T1)  

<a id="S1075"></a>
**Original · PDF p.110:**  
**English:**  

<a id="S1076"></a>
**Original · PDF p.110:**  
**English:**  

<a id="S1077"></a>
**Original · PDF p.110:** 1 0 0 0 0 0
**English:** 1 0

<a id="S1078"></a>
**Original · PDF p.110:** W 1
**English:** W 1

<a id="S1079"></a>
**Original · PDF p.110:** 0 1 0 0 0 0
**English:** 0 1 0

<a id="S1080"></a>
**Original · PDF p.110:** 1 W 2
**English:** 1 W 2

<a id="S1081"></a>
**Original · PDF p.110:** 1 0 1 0 0 1
**English:** 1 0 1

<a id="S1082"></a>
**Original · PDF p.110:** 1 W 1
**English:** 1 W 1

<a id="S1083"></a>
**Original · PDF p.110:** = H
**English:** = H

<a id="S1084"></a>
**Original · PDF p.110:** 0 0 0 0 1 0
**English:** 0 1 0

<a id="S1085"></a>
**Original · PDF p.110:** 2 W 2
**English:** 2 W 2

<a id="S1086"></a>
**Original · PDF p.110:** 1 0 0 0 0 1           
**English:** 1 0 1           

<a id="S1087"></a>
**Original · PDF p.110:**  
**English:**  

<a id="S1088"></a>
**Original · PDF p.110:**           
**English:**           

<a id="S1089"></a>
**Original · PDF p.110:** 0 0 0 1 1 0
**English:** 0 1 0

<a id="S1090"></a>
**Original · PDF p.110:** 2 T1 T2
**English:** 2 T1 T2

<a id="S1091"></a>
**Original · PDF p.110:** 
**English:** 

<a id="S1092"></a>
**Original · PDF p.110:** 
**English:** 

<a id="S1093"></a>
**Original · PDF p.110:** 
**English:** 

<a id="S1094"></a>
**Original · PDF p.110:** 
**English:** 

<a id="S1095"></a>
**Original · PDF p.110:** 1 0 0 0 0 0 0 1 0 0 0 0 1 0 1 0 0 1
**English:** 1 0 1

<a id="S1096"></a>
**Original · PDF p.110:** = rank
**English:** = rank

<a id="S1097"></a>
**Original · PDF p.110:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S1098"></a>
**Original · PDF p.110:** 0 0 0 0 1 0 1 0 0 0 0 1          
**English:** 0 1          

<a id="S1099"></a>
**Original · PDF p.110:** 
**English:** 

<a id="S1100"></a>
**Original · PDF p.110:** 
**English:** 

<a id="S1101"></a>
**Original · PDF p.110:**          
**English:**          

<a id="S1102"></a>
**Original · PDF p.110:** 0 0 0 1 1 0
**English:** 0 1 0

<a id="S1103"></a>
**Original · PDF p.110:** = 6 · F
**English:** = 6 · F

<a id="E295"></a>
**Equation E295 · PDF p.110 · low confidence**

**Original source text:** 2 = 3F (4.26)

![Original equation E295](assets/equations/E295.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-111"></a>
## PDF page 111

<a id="H204"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="E296"></a>
**Equation E296 · PDF p.111 · low confidence**

**Original source text:** H(W1) = F (4.27)

![Original equation E296](assets/equations/E296.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1104"></a>
**Original · PDF p.111:** H(Z1, X21) = H(W 1
**English:** H(Z1, X21) = H(W 1

<a id="S1105"></a>
**Original · PDF p.111:** 1 ⊕W 1 2 ⊕T2, T1, W 1 1 ⊕T2, W 2 2 ⊕T1)
**English:** 1 ⊕W 1 2 ⊕T2, T1, W 1 ⊕T2, W 2 ⊕T1)

<a id="S1106"></a>
**Original · PDF p.111:**   
**English:**   

<a id="S1107"></a>
**Original · PDF p.111:** 
**English:** 

<a id="S1108"></a>
**Original · PDF p.111:** W 1
**English:** W 1

<a id="S1109"></a>
**Original · PDF p.111:** 
**English:** 

<a id="S1110"></a>
**Original · PDF p.111:**  1 W 2
**English:**  1 W 2

<a id="S1111"></a>
**Original · PDF p.111:** 1 0 1 0 0 1
**English:** 1 0 1

<a id="S1112"></a>
**Original · PDF p.111:** 1 W 1
**English:** 1 W 1

<a id="S1113"></a>
**Original · PDF p.111:** 0 0 0 0 1 0
**English:** 0 1 0

<a id="S1114"></a>
**Original · PDF p.111:** = H
**English:** = H

<a id="S1115"></a>
**Original · PDF p.111:** 2 W 2
**English:** 2 W 2

<a id="S1116"></a>
**Original · PDF p.111:** 1 0 0 0 0 1 
**English:** 1 0 1 

<a id="S1117"></a>
**Original · PDF p.111:** 
**English:** 

<a id="S1118"></a>
**Original · PDF p.111:** 0 0 0 1 1 0
**English:** 0 1 0

<a id="S1119"></a>
**Original · PDF p.111:**            
**English:**            

<a id="S1120"></a>
**Original · PDF p.111:**          
**English:**          

<a id="S1121"></a>
**Original · PDF p.111:** 2 T1 T2
**English:** 2 T1 T2

<a id="S1122"></a>
**Original · PDF p.111:**  
**English:**  

<a id="S1123"></a>
**Original · PDF p.111:**  
**English:**  

<a id="S1124"></a>
**Original · PDF p.111:** 1 0 1 0 0 1 0 0 0 0 1 0
**English:** 1 0

<a id="S1125"></a>
**Original · PDF p.111:** = rank
**English:** = rank

<a id="S1126"></a>
**Original · PDF p.111:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S1127"></a>
**Original · PDF p.111:** 1 0 0 0 0 1
**English:** 1 0 1

<a id="S1128"></a>
**Original · PDF p.111:**     
**English:**     

<a id="S1129"></a>
**Original · PDF p.111:**      
**English:**      

<a id="S1130"></a>
**Original · PDF p.111:** 
**English:** 

<a id="S1131"></a>
**Original · PDF p.111:** 0 0 0 1 1 0
**English:** 0 1 0

<a id="S1132"></a>
**Original · PDF p.111:** = 4 · F
**English:** = 4 · F

<a id="E297"></a>
**Equation E297 · PDF p.111 · low confidence**

**Original source text:** 2 = 2F (4.28)

![Original equation E297](assets/equations/E297.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1133"></a>
**Original · PDF p.111:** 将式(4.26)、(4.27)、(4.28)结合可以得到互信息
**English:** Inter-information-sharing information can be obtained from the combination of , , , and combined with the combination of , , , , and the combination of for the acquisition of mutual information and information between the two sets of and the combination of , , , and , which together would provide mutual information and access mutual information can be obtained from the combination of the and the combined information of the -X- - - - - - - - , Z

<a id="E298"></a>
**Equation E298 · PDF p.111 · low confidence**

**Original source text:** I(W1; Z1, X21) = H(W1) + H(Z1, X21) −H(W1, Z1, X21) = F + 2F −3F = 0

![Original equation E298](assets/equations/E298.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H205"></a>
### 8. 证明I(W2; Z2, X21) = 0:
**English:** 8. ProofI(W2; Z2, X21) = 0:

<a id="S1134"></a>
**Original · PDF p.111:** H(W2, Z2, X21) = H(W2, W 2
**English:** H(W2, Z2, X21) = H(W2, W 2

<a id="S1135"></a>
**Original · PDF p.111:** 1 ⊕W 2 2 ⊕T1, T2, W 1 1 ⊕T2, W 2 2 ⊕T1)
**English:** 1 ⊕W 2 ⊕T1, T2, W 1 ⊕T2, W 2 ⊕T1)

<a id="S1136"></a>
**Original · PDF p.111:** = H(W 1
**English:** = H(W 1

<a id="S1137"></a>
**Original · PDF p.111:** 2 , W 2 2 , W 2 1 ⊕W 2 2 ⊕T1, T2, W 1 1 ⊕T2, W 2 2 ⊕T1) 
**English:** 2 , W 2 , W 2 1 ⊕W 2 ⊕T1, T2, W 1 ⊕T2, W 2 ⊕T1) 

<a id="S1138"></a>
**Original · PDF p.111:** 
**English:** 

<a id="S1139"></a>
**Original · PDF p.111:** 
**English:** 

<a id="S1140"></a>
**Original · PDF p.111:**   
**English:**   

<a id="S1141"></a>
**Original · PDF p.111:** 0 0 1 0 0 0
**English:** 0 1 0

<a id="S1142"></a>
**Original · PDF p.111:** W 1
**English:** W 1

<a id="S1143"></a>
**Original · PDF p.111:** 0 0 0 1 0 0
**English:** 0 1 0

<a id="S1144"></a>
**Original · PDF p.111:** 1 W 2
**English:** 1 W 2

<a id="S1145"></a>
**Original · PDF p.111:** 0 1 0 1 1 0
**English:** 0 1 0

<a id="S1146"></a>
**Original · PDF p.111:** 1 W 1
**English:** 1 W 1

<a id="S1147"></a>
**Original · PDF p.111:** = H
**English:** = H

<a id="S1148"></a>
**Original · PDF p.111:** 0 0 0 0 0 1
**English:** 0 1

<a id="S1149"></a>
**Original · PDF p.111:** 2 W 2
**English:** 2 W 2

<a id="S1150"></a>
**Original · PDF p.111:** 1 0 0 0 0 1          
**English:** 1 0 1          

<a id="S1151"></a>
**Original · PDF p.111:** 
**English:** 

<a id="S1152"></a>
**Original · PDF p.111:** 
**English:** 

<a id="S1153"></a>
**Original · PDF p.111:**            
**English:**            

<a id="S1154"></a>
**Original · PDF p.111:** 0 0 0 1 1 0
**English:** 0 1 0

<a id="S1155"></a>
**Original · PDF p.111:** 2 T1 T2
**English:** 2 T1 T2


<a id="pdf-page-112"></a>
## PDF page 112

<a id="S1156"></a>
**Original · PDF p.112:** 
**English:** 

<a id="S1157"></a>
**Original · PDF p.112:** 
**English:** 

<a id="S1158"></a>
**Original · PDF p.112:** 
**English:** 

<a id="S1159"></a>
**Original · PDF p.112:** 
**English:** 

<a id="S1160"></a>
**Original · PDF p.112:** 0 0 1 0 0 0 0 0 0 1 0 0 0 1 0 1 1 0
**English:** 0 1 0

<a id="S1161"></a>
**Original · PDF p.112:** = rank
**English:** = rank

<a id="S1162"></a>
**Original · PDF p.112:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S1163"></a>
**Original · PDF p.112:** 0 0 0 0 0 1 1 0 0 0 0 1           
**English:** 0 1           

<a id="S1164"></a>
**Original · PDF p.112:**           
**English:**           

<a id="S1165"></a>
**Original · PDF p.112:** 0 0 0 1 1 0
**English:** 0 1 0

<a id="S1166"></a>
**Original · PDF p.112:** = 6 · F
**English:** = 6 · F

<a id="E299"></a>
**Equation E299 · PDF p.112 · low confidence**

**Original source text:** 2 = 3F (4.29)

![Original equation E299](assets/equations/E299.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E300"></a>
**Equation E300 · PDF p.112 · low confidence**

**Original source text:** H(W2) = F (4.30)

![Original equation E300](assets/equations/E300.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1167"></a>
**Original · PDF p.112:** H(Z2, X21) = H(W 2
**English:** H(Z2, X21) = H(W 2

<a id="S1168"></a>
**Original · PDF p.112:** 1 ⊕W 2 2 ⊕T1, T2, W 1 1 ⊕T2, W 2 2 ⊕T1) 
**English:** 1 ⊕W 2 ⊕T1, T2, W 1 ⊕T2, W 2 ⊕T1) 

<a id="S1169"></a>
**Original · PDF p.112:**    W 1
**English:**    W 1

<a id="S1170"></a>
**Original · PDF p.112:** 
**English:** 

<a id="S1171"></a>
**Original · PDF p.112:** 
**English:** 

<a id="S1172"></a>
**Original · PDF p.112:** 0 1 0 1 1 0
**English:** 0 1 0

<a id="S1173"></a>
**Original · PDF p.112:** 1 W 2
**English:** 1 W 2

<a id="S1174"></a>
**Original · PDF p.112:** 0 0 0 0 0 1
**English:** 0 1

<a id="S1175"></a>
**Original · PDF p.112:** 1 W 1
**English:** 1 W 1

<a id="S1176"></a>
**Original · PDF p.112:** = H
**English:** = H

<a id="S1177"></a>
**Original · PDF p.112:** 1 0 0 0 0 1
**English:** 1 0 1

<a id="S1178"></a>
**Original · PDF p.112:** 2 W 2
**English:** 2 W 2

<a id="S1179"></a>
**Original · PDF p.112:** 
**English:** 

<a id="S1180"></a>
**Original · PDF p.112:** 
**English:** 

<a id="S1181"></a>
**Original · PDF p.112:** 0 0 0 1 1 0
**English:** 0 1 0

<a id="S1182"></a>
**Original · PDF p.112:**            
**English:**            

<a id="S1183"></a>
**Original · PDF p.112:**          
**English:**          

<a id="S1184"></a>
**Original · PDF p.112:** 2 T1 T2
**English:** 2 T1 T2

<a id="S1185"></a>
**Original · PDF p.112:**  
**English:**  

<a id="S1186"></a>
**Original · PDF p.112:**  
**English:**  

<a id="S1187"></a>
**Original · PDF p.112:** 0 1 0 1 1 0 0 0 0 0 0 1
**English:** 0 1

<a id="S1188"></a>
**Original · PDF p.112:** = rank
**English:** = rank

<a id="S1189"></a>
**Original · PDF p.112:** · H(W 1 1 )
**English:** · H(W 1 )

<a id="S1190"></a>
**Original · PDF p.112:** 1 0 0 0 0 1      
**English:** 1 0 1      

<a id="S1191"></a>
**Original · PDF p.112:**      
**English:**      

<a id="S1192"></a>
**Original · PDF p.112:** 0 0 0 1 1 0
**English:** 0 1 0

<a id="S1193"></a>
**Original · PDF p.112:** = 4 · F
**English:** = 4 · F

<a id="E301"></a>
**Equation E301 · PDF p.112 · low confidence**

**Original source text:** 2 = 2F (4.31)

![Original equation E301](assets/equations/E301.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1194"></a>
**Original · PDF p.112:** 将式(4.29)、(4.30)、(4.31)结合可以得到互信息
**English:** Inter-information-sharing information can be obtained from the combination of , , , and combined with the combination of , , , , and the combination of for the acquisition of mutual information and information between the two sets of and the combination of , , , and , which together would provide mutual information and access mutual information can be obtained from the combination of the and the combined information of the -X- - - - - - - - , Z

<a id="E302"></a>
**Equation E302 · PDF p.112 · low confidence**

**Original source text:** I(W2; Z2, X21) = H(W2) + H(Z2, X21) −H(W2, Z2, X21) = F + 2F −3F = 0

![Original equation E302](assets/equations/E302.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1195"></a>
**Original · PDF p.112:** 至此，已对该编码方案在四种请求组合下的安全性完成了证明，说明本章给出的 编码方案在与生成元数值的匹配性、解码的正确性以及编码与传输过程中的安全 性三个方面均满足模型的各项要求。
**English:** So far, the safety of the coding program has been certified for the four request combinations of four requests for the coding program, which has been validated for the safety of the coding program under the four request combinations, to show that the coding program given in this chapter meets the model requirements in terms of matching the metanumeric values generated, the correctness of decoding codes, and the safety of the code and transmission process in three ways: matching the matching of metanumeric values generated, the correctness of decoding and safety during the coding and transmission process.

<a id="S1196"></a>
**Original · PDF p.112:** 下面关注生成元[1, 0, 1, 1, 1, 1, 1, 0] 对应的编码缓存方案：
**English:** The following concerns concern the following concern about the encoded cache program that generates a log-cod corresponding code cache program for generating a gen-te equivalent code cache program: Gene-gen root : Gene-te corresponding code cache program:

<a id="S1197"></a>
**Original · PDF p.112:** Z1 = T1 Z2 = T2
**English:** Z1 = T1 Z2 = T2


<a id="pdf-page-113"></a>
## PDF page 113

<a id="H206"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="S1198"></a>
**Original · PDF p.113:** X11 = W1 X12 = W1 ⊕T1 X21 = W1 ⊕T2 X22 = ∅
**English:** X11 = W1 X12 = W1 ⊕T1 X21 = W1 ⊕T2 X22 = ∅

<a id="S1199"></a>
**Original · PDF p.113:** 当两个用户均申请文件1 时，直接明文发送。当用户1 申请文件1、用户2 申请文件2 时（此时F2 = 0，文件2 内容为空），将文件1 用密钥T1 加密，用户1 可解码出文件1， 用户2 不可；当用户1 申请文件2、用户2 申请文件1 时，用密钥T2 加密，用户2 可解 码出文件1，用户1 不可。 下面简要给出该编码方案的安全性证明。
**English:** When both users apply file 1, send it directly and send it directly. When the user requests file 1 for file 1 and user 2 for file 2 (F2 = 0 and file 2 is empty), when the user requests file 2 (F2 = 0 and file 2 is empty), the user uses file 1 as key T1 encryption, user 1 decodes file 1 and user 2 decodes file 1, user 2 cannot; when the user 1 applies file 2 and user 2 requests file 1, the key T2 encryption is used to encrys this file 2 and user 2 requests file 1, the user 2 de decodes file 1 and user 1 cannot. The following is a brief example of the security certificate for this code program. The following is a short example of the security certificate for this code program.

<a id="E303"></a>
**Equation E303 · PDF p.113 · low confidence**

**Original source text:** 1. 证明I(W2; Z1, X11) = I(W2; Z2, X11) = I(W2; Z1, X12) = I(W2; Z2, X21) = 0:

![Original equation E303](assets/equations/E303.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1200"></a>
**Original · PDF p.113:** 首先由于H(W2) = 0
**English:** First because of H(W2) = 0 = 0 = 0, first of first because H(W2)(W2)) = 0 = 0 = 0 = 0 = 0 (W2)) first because H(W2)(W2)) = 0 = 0 = 0 = 0 (0) = 0 (0) = 0 (0) = (W2) (W2)) = 0 (W2) (W2)) = 0 (H(W2)) = (W2) (W2)) = 0 (0) = 0 (0) = 0 (W2)) (W) (W2)) (H(W2)) = (W2)) (W2) (W2)) (W2)) (W(W2))) ((W2))) (H(W)) = (0) = 0 ( 0) (0) (0) (0) (0) (0) (H((((((((W 2)))))))

<a id="E304"></a>
**Equation E304 · PDF p.113 · low confidence**

**Original source text:** I(W2; Z1, X11) = I(W2; Z2, X11) = I(W2; Z1, X12) = I(W2; Z2, X21) = 0

![Original equation E304](assets/equations/E304.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H207"></a>
### 2. 证明I(W1; Z2, X12) = 0:
**English:** 2. ProofI(W1; Z2, X12) = 0:

<a id="S1201"></a>
**Original · PDF p.113:** I(W1; Z2, X12) = H(W1) + H(Z2, X12) −H(W1, Z2, X12) = H(W1) + H(T2, W1 ⊕T1) −H(W1, T2, W1 ⊕T1)
**English:** I(W1; Z2, X12) = H(W1) + H(Z2, X12) −H(W1, Z2, X12) = H(W1) + H(T2, W1 ⊕T1) −H(W1, T2, W1 ⊕T1)

<a id="S1202"></a>
**Original · PDF p.113:** 
**English:** 

<a id="S1203"></a>
**Original · PDF p.113:**   
**English:**   

<a id="S1204"></a>
**Original · PDF p.113:**  
**English:**  

<a id="S1205"></a>
**Original · PDF p.113:**   
**English:**   

<a id="S1206"></a>
**Original · PDF p.113:** 
**English:** 

<a id="S1207"></a>
**Original · PDF p.113:** [
**English:** [

<a id="S1208"></a>
**Original · PDF p.113:** ]
**English:** ]

<a id="S1209"></a>
**Original · PDF p.113:** 1 0 0
**English:** 1 0

<a id="S1210"></a>
**Original · PDF p.113:** W1
**English:** W1

<a id="S1211"></a>
**Original · PDF p.113:** W1
**English:** W1

<a id="S1212"></a>
**Original · PDF p.113:** 0 0 1
**English:** 0 1

<a id="S1213"></a>
**Original · PDF p.113:** 0 0 1
**English:** 0 1

<a id="S1214"></a>
**Original · PDF p.113:** = H(W1) + H
**English:** = H(W1) + H

<a id="S1215"></a>
**Original · PDF p.113:**   
**English:**   

<a id="S1216"></a>
**Original · PDF p.113:**     −H
**English:**     −H

<a id="S1217"></a>
**Original · PDF p.113:**    
**English:**    

<a id="S1218"></a>
**Original · PDF p.113:**   
**English:**   

<a id="S1219"></a>
**Original · PDF p.113:**   
**English:**   

<a id="S1220"></a>
**Original · PDF p.113:** 1 1 0
**English:** 1 0

<a id="S1221"></a>
**Original · PDF p.113:** 1 1 0
**English:** 1 0

<a id="S1222"></a>
**Original · PDF p.113:** T1 T2
**English:** T1 T2

<a id="S1223"></a>
**Original · PDF p.113:** T1 T2  
**English:** T1 T2  

<a id="S1224"></a>
**Original · PDF p.113:**  
**English:**  

<a id="S1225"></a>
**Original · PDF p.113:** ])
**English:** ])

<a id="S1226"></a>
**Original · PDF p.113:** ([
**English:** ([

<a id="S1227"></a>
**Original · PDF p.113:** 1 0 0
**English:** 1 0

<a id="S1228"></a>
**Original · PDF p.113:** 0 0 1
**English:** 0 1

<a id="S1229"></a>
**Original · PDF p.113:** 0 0 1
**English:** 0 1

<a id="S1230"></a>
**Original · PDF p.113:** = H(W1) + rank
**English:** = H(W1) + rank

<a id="S1231"></a>
**Original · PDF p.113:** · H(W1) −rank
**English:** · H(W1) −rank

<a id="S1232"></a>
**Original · PDF p.113:**    · H(W1)
**English:**    · H(W1)

<a id="S1233"></a>
**Original · PDF p.113:**    
**English:**    

<a id="S1234"></a>
**Original · PDF p.113:** 1 1 0
**English:** 1 0

<a id="S1235"></a>
**Original · PDF p.113:** 1 1 0
**English:** 1 0

<a id="S1236"></a>
**Original · PDF p.113:** = H(W1) + 2H(W1) −3H(W1) = 0
**English:** = H(W1) + 2H(W1) −3H(W1) = 0

<a id="H208"></a>
### 3. 证明I(W1; Z1, X21) = 0:
**English:** 3. ProofI(W1; Z1, X21) = 0:

<a id="S1237"></a>
**Original · PDF p.113:** I(W1; Z1, X21) = H(W1) + H(Z1, X21) −H(W1, Z1, X21) = H(W1) + H(T1, W1 ⊕T2) −H(W1, T1, W1 ⊕T2)
**English:** I(W1; Z1, X21) = H(W1) + H(Z1, X21) −H(W1, Z1, X21) = H(W1) + H(T1, W1 ⊕T2) −H(W1, T1, W1 ⊕T2)


<a id="pdf-page-114"></a>
## PDF page 114

<a id="S1238"></a>
**Original · PDF p.114:**   
**English:**   

<a id="S1239"></a>
**Original · PDF p.114:**  
**English:**  

<a id="S1240"></a>
**Original · PDF p.114:**   
**English:**   

<a id="S1241"></a>
**Original · PDF p.114:** 
**English:** 

<a id="S1242"></a>
**Original · PDF p.114:** 
**English:** 

<a id="S1243"></a>
**Original · PDF p.114:** ]
**English:** ]

<a id="S1244"></a>
**Original · PDF p.114:** [
**English:** [

<a id="S1245"></a>
**Original · PDF p.114:** 1 0 0
**English:** 1 0

<a id="S1246"></a>
**Original · PDF p.114:** W1
**English:** W1

<a id="S1247"></a>
**Original · PDF p.114:** W1
**English:** W1

<a id="S1248"></a>
**Original · PDF p.114:** 0 1 0
**English:** 0 1 0

<a id="S1249"></a>
**Original · PDF p.114:** 0 1 0
**English:** 0 1 0

<a id="S1250"></a>
**Original · PDF p.114:** = H(W1) + H
**English:** = H(W1) + H

<a id="S1251"></a>
**Original · PDF p.114:**   
**English:**   

<a id="S1252"></a>
**Original · PDF p.114:**     −H
**English:**     −H

<a id="S1253"></a>
**Original · PDF p.114:**    
**English:**    

<a id="S1254"></a>
**Original · PDF p.114:**   
**English:**   

<a id="S1255"></a>
**Original · PDF p.114:**   
**English:**   

<a id="S1256"></a>
**Original · PDF p.114:** 1 0 1
**English:** 1 0 1

<a id="S1257"></a>
**Original · PDF p.114:** 1 0 1
**English:** 1 0 1

<a id="S1258"></a>
**Original · PDF p.114:** T1 T2
**English:** T1 T2

<a id="S1259"></a>
**Original · PDF p.114:** T1 T2
**English:** T1 T2

<a id="S1260"></a>
**Original · PDF p.114:**  
**English:**  

<a id="S1261"></a>
**Original · PDF p.114:**  
**English:**  

<a id="S1262"></a>
**Original · PDF p.114:** ([
**English:** ([

<a id="S1263"></a>
**Original · PDF p.114:** ])
**English:** ])

<a id="S1264"></a>
**Original · PDF p.114:** 1 0 0
**English:** 1 0

<a id="S1265"></a>
**Original · PDF p.114:** 0 1 0
**English:** 0 1 0

<a id="S1266"></a>
**Original · PDF p.114:** 0 1 0
**English:** 0 1 0

<a id="S1267"></a>
**Original · PDF p.114:** = H(W1) + rank
**English:** = H(W1) + rank

<a id="S1268"></a>
**Original · PDF p.114:** · H(W1) −rank
**English:** · H(W1) −rank

<a id="S1269"></a>
**Original · PDF p.114:**    
**English:**    

<a id="S1270"></a>
**Original · PDF p.114:**    · H(W1)
**English:**    · H(W1)

<a id="S1271"></a>
**Original · PDF p.114:** 1 0 1
**English:** 1 0 1

<a id="S1272"></a>
**Original · PDF p.114:** 1 0 1
**English:** 1 0 1

<a id="S1273"></a>
**Original · PDF p.114:** = H(W1) + 2H(W1) −3H(W1) = 0
**English:** = H(W1) + 2H(W1) −3H(W1) = 0

<a id="H209"></a>
### 4. 证明I(W1; Z1, X22) = 0:
**English:** 4. ProofI(W1; Z1, X22) = 0:

<a id="S1274"></a>
**Original · PDF p.114:** 由于X22 = ∅ I(W1; Z1, X22) = I(W1; Z1) = H(W1) + H(Z1) −H(W1, Z1) = H(W1) + H(Z1) −H(W1, T1)
**English:** 由于X22 = ∅ I(W1; Z1, X22) = I(W1; Z1) = H(W1) + H(Z1) −H(W1, Z1) = H(W1) + H(Z1) −H(W1, T1)

<a id="S1275"></a>
**Original · PDF p.114:** 
**English:** 

<a id="S1276"></a>
**Original · PDF p.114:**   
**English:**   

<a id="S1277"></a>
**Original · PDF p.114:** [
**English:** [

<a id="S1278"></a>
**Original · PDF p.114:** ] W1
**English:** ] W1

<a id="S1279"></a>
**Original · PDF p.114:** 1 0 0
**English:** 1 0

<a id="S1280"></a>
**Original · PDF p.114:** = 2H(W1) −H
**English:** = 2H(W1) −H

<a id="S1281"></a>
**Original · PDF p.114:**   
**English:**   

<a id="S1282"></a>
**Original · PDF p.114:**     
**English:**     

<a id="S1283"></a>
**Original · PDF p.114:** 0 1 0
**English:** 0 1 0

<a id="S1284"></a>
**Original · PDF p.114:** T1 T2
**English:** T1 T2

<a id="S1285"></a>
**Original · PDF p.114:** ([
**English:** ([

<a id="S1286"></a>
**Original · PDF p.114:** ])
**English:** ])

<a id="S1287"></a>
**Original · PDF p.114:** 1 0 0
**English:** 1 0

<a id="S1288"></a>
**Original · PDF p.114:** = 2H(W1) −rank
**English:** = 2H(W1) −rank

<a id="S1289"></a>
**Original · PDF p.114:** · H(W1)
**English:** · H(W1)

<a id="S1290"></a>
**Original · PDF p.114:** 0 1 0
**English:** 0 1 0

<a id="S1291"></a>
**Original · PDF p.114:** = 2H(W1) −2H(W1) = 0
**English:** = 2H(W1) −2H(W1) = 0

<a id="H210"></a>
### 5. 证明I(W1; Z2, X22) = 0:
**English:** 5. ProofI(W1; Z2, X22) = 0:

<a id="S1292"></a>
**Original · PDF p.114:** 由于X22 = ∅ I(W1; Z2, X22) = I(W1; Z2) = H(W1) + H(Z2) −H(W1, Z2) = H(W1) + H(Z2) −H(W1, T2)
**English:** 由于X22 = ∅ I(W1; Z2, X22) = I(W1; Z2) = H(W1) + H(Z2) −H(W1, Z2) = H(W1) + H(Z2) −H(W1, T2)

<a id="S1293"></a>
**Original · PDF p.114:**  
**English:**  

<a id="S1294"></a>
**Original · PDF p.114:** 
**English:** 

<a id="S1295"></a>
**Original · PDF p.114:** 
**English:** 

<a id="S1296"></a>
**Original · PDF p.114:** [
**English:** [

<a id="S1297"></a>
**Original · PDF p.114:** ] W1
**English:** ] W1

<a id="S1298"></a>
**Original · PDF p.114:** 1 0 0
**English:** 1 0

<a id="S1299"></a>
**Original · PDF p.114:** = 2H(W1) −H
**English:** = 2H(W1) −H

<a id="S1300"></a>
**Original · PDF p.114:**    
**English:**    

<a id="S1301"></a>
**Original · PDF p.114:**   
**English:**   

<a id="S1302"></a>
**Original · PDF p.114:** 
**English:** 

<a id="S1303"></a>
**Original · PDF p.114:** 0 0 1
**English:** 0 1

<a id="S1304"></a>
**Original · PDF p.114:** T1 T2
**English:** T1 T2


<a id="pdf-page-115"></a>
## PDF page 115

<a id="H211"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="S1305"></a>
**Original · PDF p.115:** ([
**English:** ([

<a id="S1306"></a>
**Original · PDF p.115:** ])
**English:** ])

<a id="S1307"></a>
**Original · PDF p.115:** 1 0 0
**English:** 1 0

<a id="S1308"></a>
**Original · PDF p.115:** = 2H(W1) −rank
**English:** = 2H(W1) −rank

<a id="S1309"></a>
**Original · PDF p.115:** · H(W1)
**English:** · H(W1)

<a id="S1310"></a>
**Original · PDF p.115:** 0 0 1
**English:** 0 1

<a id="S1311"></a>
**Original · PDF p.115:** = 2H(W1) −2H(W1) = 0
**English:** = 2H(W1) −2H(W1) = 0

<a id="S1312"></a>
**Original · PDF p.115:** 至此，已证明本章提出的编码缓存方案满足安全性所需的8 条互信息为零的约束。 最后关注生成元[0, 1, 1, 1, 0, 1, 1, 1] 对应的编码缓存方案：
**English:** So far, it has proved that the code cache program proposed in this chapter has proved to be a zero-zero constraint of eight mutual information checks of eight mutual information requirements required to satisfy security requirements for the code cache program proposed in this chapter. Finally, attention is focused on the code cache program that generates a code cache program that produces a corresponding code cache corresponding to the code cache that produces [0, 1, 1, 1, 0, 1, 1, 1] in the [0, 1, 1, 1, 0, 1, 1, 1]-S-Sz-SzX-X-X-S-Syys-Sz- -X-X-X-X: The following coded caching program: The coded caching program that generates a code cache corresponding to the code cache that generates : The final concern is to the last concern to be a code cache program that produces a code cache corresponding to the generation of : The code cache program that produces a log - -Z(S -S Z corresponding to :: The coding program: The coding program: The 8 mutual information zero

<a id="S1313"></a>
**Original · PDF p.115:** Z1 = T1 Z2 = T2 X11 = ∅ X12 = W2 ⊕T2 X21 = W2 ⊕T1 X22 = W2
**English:** Z1 = T1 Z2 = T2 X11 = ∅ X12 = W2 ⊕T2 X21 = W2 ⊕T1 X22 = W2

<a id="S1314"></a>
**Original · PDF p.115:** 关于生成元[0, 1, 1, 1, 0, 1, 1, 1] 的解码确定性证明与编码传输过程的安全性证明，与上述 生成元[1, 0, 1, 1, 1, 1, 1, 0] 的证明几乎完全一致，只需将W1 与W2 的位置互换即可，不 再赘述。
**English:** The certificate of security of the decoding certainty certificate and the coding transfer process for generating decoding certainty certification and code transfer process for the generation of mod- , which is almost entirely consistent with the above certificate for generating mod , is almost identical to the above certificate for the security of the process of coding and coding transfer of decoding certainty certification and safety of the process of transfer of the code to generate mod , which simply needs to swap the location of W1 with the location of W2 with only the replacement of the location of W1 with the location of W2, without further elaboration.

<a id="H212"></a>
### 4.5 当N = K = 2 时安全性问题的逆定理证明
**English:** 4.5 当N = K = 2 时安全性问题的Converse proof

<a id="S1315"></a>
**Original · PDF p.115:** 本节推导用于描述N = 2 个文件、K = 2 个用户问题所对应的8 维锥体的最紧致 不等式。 首先列出所用的确定性约束与安全性约束：
**English:** This section of the de extrasi this detuce is used to describe the most tight and heterest differences of the 8-dimensional cone cones for N = 2 files, user questions for the 8-dimensional cone with the 8-dimensional cone variance type corresponding to the N = 2 files, user questions. First, the list of the deter-de-st this and security bindings used is first used: the list of deter-sum and security bindings: the first of the definitive and security bindings: the definitive and security bindings used to be listed. First, the first of the list is given for the definitive and security bindings: the bindings used and the security bindings: the first list of the definitive and security bindings and safety bindings: the security bindings: the first list of the most defined and safety bindings that are used to be used. The first list is the most different variations. the difference variable. The first to list the most defined and security bindings and bindings that are safety bindings: bindings and security bindings: security

<a id="S1316"></a>
**Original · PDF p.115:** H(W2) + H(Z1, X11) = H(W2, Z1, X11) H(W2) + H(Z2, X11) = H(W2, Z2, X11) H(W2) + H(Z1, X12) = H(W2, Z1, X12) H(W1) + H(Z2, X12) = H(W1, Z2, X12) H(W1) + H(Z1, X21) = H(W1, Z1, X21) H(W2) + H(Z2, X21) = H(W2, Z2, X21) H(W1) + H(Z1, X22) = H(W1, Z1, X22) H(W1) + H(Z2, X22) = H(W1, Z2, X22)
**English:** H(W2) + H(Z1, X11) = H(W2, Z1, X11) H(W2) + H(Z2, X11) = H(W2, Z2, X11) H(W2) + H(Z1, X12) = H(W2, Z1, X12) H(W1) + H(Z2, X12) = H(W1, Z2, X12) H(W1) + H(Z1, X21) = H(W1, Z1, X21) H(W2) + H(Z2, X21) = H(W2, Z2, X21) H(W1) + H(Z1, X22) = H(W1, Z1, X22) H(W1) + H(Z2, X22) = H(W1, Z2, X22)

<a id="S1317"></a>
**Original · PDF p.115:** H(Z1, X11) = H(W1, Z1, X11) H(Z2, X11) = H(W1, Z2, X11) H(Z1, X12) = H(W1, Z1, X12)
**English:** H(Z1, X11) = H(W1, Z1, X11) H(Z2, X11) = H(W1, Z2, X11) H(Z1, X12) = H(W1, Z1, X12)


<a id="pdf-page-116"></a>
## PDF page 116

<a id="S1318"></a>
**Original · PDF p.116:** H(Z2, X12) = H(W2, Z2, X12) H(Z1, X21) = H(W2, Z1, X21) H(Z2, X21) = H(W1, Z2, X21) H(Z1, X22) = H(W2, Z1, X22) H(Z2, X22) = H(W2, Z2, X22)
**English:** H(Z2, X12) = H(W2, Z2, X12) H(Z1, X21) = H(W2, Z1, X21) H(Z2, X21) = H(W1, Z2, X21) H(Z1, X22) = H(W2, Z1, X22) H(Z2, X22) = H(W2, Z2, X22)

<a id="S1319"></a>
**Original · PDF p.116:** 根据安全性约束所隐含的互信息为零的条件，可进一步推导出以下结论（若A 与(B, C) 的互信息为零，则A 与B、A 与C 的互信息均为零）：
**English:** On the basis of the zero-for-for-information exchange implied by the security constraints, the following conclusions (if the mutual information of A and (B, C) is zero, the mutual information of A and B, A and B, A and C is zero if A and (B, C) are zero) and the following conclusions (if A and B (B, C) are zero) can be further extra information based on the zero-for-information exchange implied by security constraints: if A and B, B, C) are zero for A and B, B, A and B, A and C are zero for A and B, B, A and C: If A and C are zero for each information exchange information: A and B, A and B, A and C are zero for each information exchange information of A and B, A and C: Both A and C are zero for each information exchange information and B and C are zero: The following conclusions can be further derived from the following conclusion (e-for-for-for A and C are zero information exchange

<a id="S1320"></a>
**Original · PDF p.116:** H(W1) + H(Z1) = H(W1, Z1) H(W1) + H(Z2) = H(W1, Z2) H(W2) + H(Z1) = H(W2, Z1) H(W2) + H(Z2) = H(W2, Z2) H(W2) + H(X11) = H(W2, X11) H(W1) + H(X12) = H(W1, X12) H(W2) + H(X12) = H(W2, X12) H(W1) + H(X21) = H(W1, X21) H(W2) + H(X21) = H(W2, X21) H(W1) + H(X22) = H(W1, X22)
**English:** H(W1) + H(Z1) = H(W1, Z1) H(W1) + H(Z2) = H(W1, Z2) H(W2) + H(Z1) = H(W2, Z1) H(W2) + H(Z2) = H(W2, Z2) H(W2) + H(X11) = H(W2, X11) H(W1) + H(X12) = H(W1, X12) H(W2) + H(X12) = H(W2, X12) H(W1) + H(X21) = H(W1, X21) H(W2) + H(X21) = H(W2, X21) H(W1) + H(X22) = H(W1, X22)

<a id="S1321"></a>
**Original · PDF p.116:** 利用上述推导出的等式，可进一步得到如下推导：
**English:** Using the equation equations derived from the above derived equations, the following further de extra extras may be further derived:

<a id="H213"></a>
### 1. 推导公式H(Z1) ≥H(W1):
**English:** 1. 推导EquationH(Z1) ≥H(W1):

<a id="S1322"></a>
**Original · PDF p.116:** H(Z1) + H(Z1, X12) = H(Z1) + H(W1, Z1, X12) ≥H(Z1) + H(W1, X12) = H(Z1) + H(W1) + H(X12) ≥H(Z1, X12) + H(W1)
**English:** H(Z1) + H(Z1, X12) = H(Z1) + H(W1, Z1, X12) ≥H(Z1) + H(W1, X12) = H(Z1) + H(W1) + H(X12) ≥H(Z1, X12) + H(W1)

<a id="E305"></a>
**Equation E305 · PDF p.116 · low confidence**

**Original source text:** ⇒H(Z1) ≥H(W1) (4.32)

![Original equation E305](assets/equations/E305.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H214"></a>
### 2. 推导公式H(Z2) ≥H(W1):
**English:** 2. 推导EquationH(Z2) ≥H(W1):

<a id="S1323"></a>
**Original · PDF p.116:** H(Z2) + H(Z2, X21) = H(Z2) + H(W1, Z2, X21) ≥H(Z2) + H(W1, X21)
**English:** H(Z2) + H(Z2, X21) = H(Z2) + H(W1, Z2, X21) ≥H(Z2) + H(W1, X21)


<a id="pdf-page-117"></a>
## PDF page 117

<a id="H215"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="S1324"></a>
**Original · PDF p.117:** = H(Z2) + H(W1) + H(X21) ≥H(Z2, X21) + H(W1)
**English:** = H(Z2) + H(W1) + H(X21) ≥H(Z2, X21) + H(W1)

<a id="E306"></a>
**Equation E306 · PDF p.117 · low confidence**

**Original source text:** ⇒H(Z2) ≥H(W1) (4.33)

![Original equation E306](assets/equations/E306.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H216"></a>
### 3. 推导公式H(Z1) ≥H(W2):
**English:** 3. 推导EquationH(Z1) ≥H(W2):

<a id="S1325"></a>
**Original · PDF p.117:** H(Z1) + H(Z1, X21) = H(Z1) + H(W2, Z1, X21) ≥H(Z1) + H(W2, X21) = H(Z1) + H(W2) + H(X21) ≥H(Z1, X21) + H(W2)
**English:** H(Z1) + H(Z1, X21) = H(Z1) + H(W2, Z1, X21) ≥H(Z1) + H(W2, X21) = H(Z1) + H(W2) + H(X21) ≥H(Z1, X21) + H(W2)

<a id="E307"></a>
**Equation E307 · PDF p.117 · low confidence**

**Original source text:** ⇒H(Z1) ≥H(W2) (4.34)

![Original equation E307](assets/equations/E307.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H217"></a>
### 4. 推导公式H(Z2) ≥H(W2):
**English:** 4. 推导EquationH(Z2) ≥H(W2):

<a id="S1326"></a>
**Original · PDF p.117:** H(Z2) + H(Z2, X12) = H(Z2) + H(W2, Z2, X12) ≥H(Z2) + H(W2, X12) = H(Z2) + H(W2) + H(X12) ≥H(Z2, X12) + H(W2)
**English:** H(Z2) + H(Z2, X12) = H(Z2) + H(W2, Z2, X12) ≥H(Z2) + H(W2, X12) = H(Z2) + H(W2) + H(X12) ≥H(Z2, X12) + H(W2)

<a id="E308"></a>
**Equation E308 · PDF p.117 · low confidence**

**Original source text:** ⇒H(Z2) ≥H(W2) (4.35)

![Original equation E308](assets/equations/E308.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H218"></a>
### 5. 推导公式H(X11) ≥H(W1):
**English:** 5. 推导EquationH(X11) ≥H(W1):

<a id="S1327"></a>
**Original · PDF p.117:** H(X11) + H(Z2, X11) = H(X11) + H(W1, Z2, X11) ≥H(X11) + H(W1, Z2) = H(Z2) + H(W1) + H(X11) ≥H(Z2, X11) + H(W1)
**English:** H(X11) + H(Z2, X11) = H(X11) + H(W1, Z2, X11) ≥H(X11) + H(W1, Z2) = H(Z2) + H(W1) + H(X11) ≥H(Z2, X11) + H(W1)

<a id="E309"></a>
**Equation E309 · PDF p.117 · low confidence**

**Original source text:** ⇒H(X11) ≥H(W1) (4.36)

![Original equation E309](assets/equations/E309.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H219"></a>
### 6. 推导公式H(X22) ≥H(W2):
**English:** 6. 推导EquationH(X22) ≥H(W2):

<a id="S1328"></a>
**Original · PDF p.117:** H(X22) + H(Z2, X22) = H(X22) + H(W2, Z2, X22) ≥H(X22) + H(W2, Z2)
**English:** H(X22) + H(Z2, X22) = H(X22) + H(W2, Z2, X22) ≥H(X22) + H(W2, Z2)


<a id="pdf-page-118"></a>
## PDF page 118

<a id="S1329"></a>
**Original · PDF p.118:** = H(Z2) + H(W2) + H(X22) ≥H(Z2, X22) + H(W2)
**English:** = H(Z2) + H(W2) + H(X22) ≥H(Z2, X22) + H(W2)

<a id="E310"></a>
**Equation E310 · PDF p.118 · low confidence**

**Original source text:** ⇒H(X22) ≥H(W2) (4.37)

![Original equation E310](assets/equations/E310.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H220"></a>
### 7. 推导公式H(X12) ≥H(W1):
**English:** 7. 推导EquationH(X12) ≥H(W1):

<a id="S1330"></a>
**Original · PDF p.118:** H(X12) + H(Z1, X12) = H(X12) + H(W1, Z1, X12) ≥H(X12) + H(W1, Z1) = H(Z1) + H(W1) + H(X12) ≥H(Z1, X12) + H(W1)
**English:** H(X12) + H(Z1, X12) = H(X12) + H(W1, Z1, X12) ≥H(X12) + H(W1, Z1) = H(Z1) + H(W1) + H(X12) ≥H(Z1, X12) + H(W1)

<a id="E311"></a>
**Equation E311 · PDF p.118 · low confidence**

**Original source text:** ⇒H(X12) ≥H(W1) (4.38)

![Original equation E311](assets/equations/E311.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H221"></a>
### 8. 推导公式H(X12) ≥H(W2):
**English:** 8. 推导EquationH(X12) ≥H(W2):

<a id="S1331"></a>
**Original · PDF p.118:** H(X12) + H(Z2, X12) = H(X12) + H(W2, Z2, X12) ≥H(X12) + H(W2, Z2) = H(Z2) + H(W2) + H(X12) ≥H(Z2, X12) + H(W2)
**English:** H(X12) + H(Z2, X12) = H(X12) + H(W2, Z2, X12) ≥H(X12) + H(W2, Z2) = H(Z2) + H(W2) + H(X12) ≥H(Z2, X12) + H(W2)

<a id="E312"></a>
**Equation E312 · PDF p.118 · low confidence**

**Original source text:** ⇒H(X12) ≥H(W2) (4.39)

![Original equation E312](assets/equations/E312.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H222"></a>
### 9. 推导公式H(X21) ≥H(W1):
**English:** 9. 推导EquationH(X21) ≥H(W1):

<a id="S1332"></a>
**Original · PDF p.118:** H(X21) + H(Z2, X21) = H(X21) + H(W1, Z2, X21) ≥H(X21) + H(W1, Z2) = H(Z2) + H(W1) + H(X21) ≥H(Z2, X21) + H(W1)
**English:** H(X21) + H(Z2, X21) = H(X21) + H(W1, Z2, X21) ≥H(X21) + H(W1, Z2) = H(Z2) + H(W1) + H(X21) ≥H(Z2, X21) + H(W1)

<a id="E313"></a>
**Equation E313 · PDF p.118 · low confidence**

**Original source text:** ⇒H(X21) ≥H(W1) (4.40)

![Original equation E313](assets/equations/E313.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H223"></a>
### 10. 推导公式H(X21) ≥H(W2):
**English:** 10. 推导EquationH(X21) ≥H(W2):

<a id="S1333"></a>
**Original · PDF p.118:** H(X21) + H(Z1, X21) = H(X21) + H(W2, Z1, X21) ≥H(X21) + H(W2, Z1)
**English:** H(X21) + H(Z1, X21) = H(X21) + H(W2, Z1, X21) ≥H(X21) + H(W2, Z1)


<a id="pdf-page-119"></a>
## PDF page 119

<a id="H224"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="S1334"></a>
**Original · PDF p.119:** = H(Z1) + H(W2) + H(X21) ≥H(Z1, X21) + H(W2)
**English:** = H(Z1) + H(W2) + H(X21) ≥H(Z1, X21) + H(W2)

<a id="E314"></a>
**Equation E314 · PDF p.119 · low confidence**

**Original source text:** ⇒H(X21) ≥H(W2) (4.41)

![Original equation E314](assets/equations/E314.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1335"></a>
**Original · PDF p.119:** 上述推导出的十个公式即为描述本章研究问题的最紧致不等式，也是描述该问题所对应 的8 维锥体的面不等式。将这些不等式通过cddlib 进行面点转换，可求得上一节可达性 证明中给出的三条生成元；同时利用Benson 算法进行验证，所得结果完全一致。 此外，回顾本章对紧致不等式的推导过程，其中使用了一些当时无法判断是否紧致 的不等式。在求解出结果后，可反过来证明推导过程中所使用的不等式是紧致的，甚至 可以验证其严格取等。 首先回顾求解出的生成元：由生成元可知，R(1,2) = R(2,1) = max{F1, F2}，R(1,1) = F1，
**English:** The 10 formulas that were derived from the above-excried formulas are the most tight variations that describe the questions in the study of this chapter, and the 8-dimensional cone differences that describe the 8-cococococococococococococococococococococococtals to which the issue corresponds. These variations are the most closely differental variations that describe the issues in the study in this chapter. These variations are the H-to-V representation conversions via cdddlib, which can be obtained through a face point conversion via cdddlib, which can obtain the three generation elements given in the previous section of the certificate of a deliverables; and the validation using the Benson algorithm to be performed with the same result, which is fully consistent. , the review of this chapter on the tight-to-differentness process of reasoning, using some variations that were not able to judge whether the tightness was or not at the time.

<a id="E315"></a>
**Equation E315 · PDF p.119 · low confidence**

**Original source text:** R(2,2) = F2，其中(F1, F2) ∈{(F, F), (0, F), (F, 0)}。

![Original equation E315](assets/equations/E315.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1336"></a>
**Original · PDF p.119:** 下面在F1 = F2 = F 的情况下，验证紧致不等式推导过程中所采用的不等式均严格 取等：
**English:** The following, in the case of F1 = , the exact-tight-to-different the varyings used in the selection of the different-levels to be tested in the context of F1 = , are all the different variations used in the strictness of the differentness-differentness deduction process:

<a id="H225"></a>
### 1. 证明H(W1, Z1, X12) = H(W1, X12):
**English:** 1. ProofH(W1, Z1, X12) = H(W1, X12):

<a id="S1337"></a>
**Original · PDF p.119:** H(W1, X12)
**English:** H(W1, X12)

<a id="E316"></a>
**Equation E316 · PDF p.119 · low confidence**

**Original source text:** = H(W1) + H(X12) (4.42)

![Original equation E316](assets/equations/E316.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E317"></a>
**Equation E317 · PDF p.119 · low confidence**

**Original source text:** = H(Z1) + H(X12) (4.43)

![Original equation E317](assets/equations/E317.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E318"></a>
**Equation E318 · PDF p.119 · low confidence**

**Original source text:** ≥H(Z1, X12) (4.44)

![Original equation E318](assets/equations/E318.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E319"></a>
**Equation E319 · PDF p.119 · low confidence**

**Original source text:** = H(W1, Z1, X12) (4.45)

![Original equation E319](assets/equations/E319.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E320"></a>
**Equation E320 · PDF p.119 · low confidence**

**Original source text:** ≥H(W1, X12) (4.46)

![Original equation E320](assets/equations/E320.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E321"></a>
**Equation E321 · PDF p.119 · low confidence**

**Original source text:** ⇒H(W1, X12) ≥H(W1, Z1, X12) ≥H(W1, X12)

![Original equation E321](assets/equations/E321.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E322"></a>
**Equation E322 · PDF p.119 · low confidence**

**Original source text:** ⇒H(W1, Z1, X12) = H(W1, X12) (4.47)

![Original equation E322](assets/equations/E322.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1338"></a>
**Original · PDF p.119:** 上式各步依据如下：公式4.42 由安全性约束(4.4) 得到，即在请求组合d = (1, 2) 下用户2 无法从(Z2, X12) 中获取关于文件W1 的任何信息，由互信息非负性可知
**English:** The top step is based on the following: formula 4.42: it is obtained by security binding , security bound ( ) from formula 4.42, i. e. user 2 under the request combinationdd = (1, 2) 2 under request combinationddd = (1, 2) 2 could not retrieve any information from (Z2, X12) from file W1 from (Z2, X12) any information about file W1 from which the interoperability information is not negative, non-ne negative, no negative, no-knowable, no-not-ne negative, no-de-deinter-inter-information is non-ne negative, no-de negative, no-for-knowability, no-knowability, no-knowability, no-in information is non-inter-inter-inter-information. information.

<a id="E323"></a>
**Equation E323 · PDF p.119 · low confidence**

**Original source text:** I(W1; X12) ≤I(W1; Z2, X12) = 0，故H(W1, X12) = H(W1) + H(X12)；公式4.43

![Original equation E323](assets/equations/E323.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1339"></a>
**Original · PDF p.119:** 由本节开头前提在F1 = F2 = F 下生成元取值满足H(W1) = H(Z1) = F 推得；
**English:** The generation of a met by-value under F1 = , which is generated by the opening premise of this section, starting from this section, under F1 = , to meet H(W1) = H(W1) = H(Z1) = H(Z1) = F push; push; push; = H = H; (Z1) = F;; push; = F;;; = F; is derived from H(Z1) = F; = F; = F; is achieved by generating a met value by a met value from a met value generated by a met value under F1 = under F1 = to start of this section starting this section. The starting premise this section starts this section to this drive; = F;; = F; = F; = F; = F; = F; = F; = F; = F; = H(W(W(W1(W1 = H(H(H1

<a id="E324"></a>
**Equation E324 · PDF p.119 · low confidence**

**Original source text:** 公式4.44 由熵的子加性H(A) + H(B) ≥H(A, B)；公式4.45 由解码约束(4.3)

![Original equation E324](assets/equations/E324.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1340"></a>
**Original · PDF p.119:** 即H(W1 | Z1, X12) = 0，故添加W1 不改变联合熵；公式4.46 由熵的单调性 H(A, B, C) ≥H(A, C)。由公式4.42–4.46 夹逼即得目标等式。需特别指出，步 骤4.46 仅使用联合熵对变量的单调性，不依赖任何待证等式。本节后续各等式的 证明原理与此完全相同，均由安全性约束、生成元取值前提、熵的子加性、解码 约束与熵的单调性五类工具组合而成，故不再对每一步逐一重复说明。
**English:** The target equation is derived from formula 4.42–4.46. The formula is a target equation. In particular, it is important to note that the step is a step of 4.46 using only the single-moding of the co-altoxin to variables in the same amount is used in the single-moding of the variable using the single-modial aphids of the joint asteroxoxoxone, without relying on any of the pending-evidable equivalents. The subsequent equations of this section are identically supported by the same principles, which are all combined with safety bindings, producing a meta-re-protuce premise, sub-add-a-a-metric-by-protation, neon-sub-add-a-a-sub-a-add-a-americ five-type tools that bind the single-tial five-type tools of encadenon, so that the statements are no longer repeated at each step.


<a id="pdf-page-120"></a>
## PDF page 120

<a id="H226"></a>
### 2. 证明H(W1, Z2, X21) = H(W1, X21):
**English:** 2. ProofH(W1, Z2, X21) = H(W1, X21):

<a id="S1341"></a>
**Original · PDF p.120:** H(W1, X21) = H(W1) + H(X21) = H(Z2) + H(X21) ≥H(Z2, X21) = H(W1, Z2, X21) ≥H(W1, X21)
**English:** H(W1, X21) = H(W1) + H(X21) = H(Z2) + H(X21) ≥H(Z2, X21) = H(W1, Z2, X21) ≥H(W1, X21)

<a id="E325"></a>
**Equation E325 · PDF p.120 · low confidence**

**Original source text:** ⇒H(W1, X21) ≥H(W1, Z2, X21) ≥H(W1, X21)

![Original equation E325](assets/equations/E325.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E326"></a>
**Equation E326 · PDF p.120 · low confidence**

**Original source text:** ⇒H(W1, Z2, X21) = H(W1, X21) (4.48)

![Original equation E326](assets/equations/E326.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H227"></a>
### 3. 证明H(W2, Z1, X21) = H(W2, X21):
**English:** 3. ProofH(W2, Z1, X21) = H(W2, X21):

<a id="S1342"></a>
**Original · PDF p.120:** H(W2, X21) = H(W2) + H(X21) = H(Z1) + H(X21) ≥H(Z1, X21) = H(W2, Z1, X21) ≥H(W2, X21)
**English:** H(W2, X21) = H(W2) + H(X21) = H(Z1) + H(X21) ≥H(Z1, X21) = H(W2, Z1, X21) ≥H(W2, X21)

<a id="E327"></a>
**Equation E327 · PDF p.120 · low confidence**

**Original source text:** ⇒H(W2, X21) ≥H(W2, Z1, X21) ≥H(W2, X21)

![Original equation E327](assets/equations/E327.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E328"></a>
**Equation E328 · PDF p.120 · low confidence**

**Original source text:** ⇒H(W2, Z1, X21) = H(W2, X21) (4.49)

![Original equation E328](assets/equations/E328.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H228"></a>
### 4. 证明H(W2, Z2, X12) = H(W2, X12):
**English:** 4. ProofH(W2, Z2, X12) = H(W2, X12):

<a id="S1343"></a>
**Original · PDF p.120:** H(W2, X12) = H(W2) + H(X12) = H(Z2) + H(X12) ≥H(Z2, X12) = H(W2, Z2, X12) ≥H(W2, X12)
**English:** H(W2, X12) = H(W2) + H(X12) = H(Z2) + H(X12) ≥H(Z2, X12) = H(W2, Z2, X12) ≥H(W2, X12)

<a id="E329"></a>
**Equation E329 · PDF p.120 · low confidence**

**Original source text:** ⇒H(W2, X12) ≥H(W2, Z2, X12) ≥H(W2, X12)

![Original equation E329](assets/equations/E329.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E330"></a>
**Equation E330 · PDF p.120 · low confidence**

**Original source text:** ⇒H(W2, Z2, X12) = H(W2, X12) (4.50)

![Original equation E330](assets/equations/E330.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H229"></a>
### 5. 证明H(W1, Z2, X11) = H(W1, Z2):
**English:** 5. ProofH(W1, Z2, X11) = H(W1, Z2):

<a id="S1344"></a>
**Original · PDF p.120:** H(W1, Z2)
**English:** H(W1, Z2)


<a id="pdf-page-121"></a>
## PDF page 121

<a id="H230"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="S1345"></a>
**Original · PDF p.121:** = H(W1) + H(Z2) = H(X11) + H(Z2) ≥H(Z2, X11) = H(W1, Z2, X11) ≥H(W1, Z2)
**English:** = H(W1) + H(Z2) = H(X11) + H(Z2) ≥H(Z2, X11) = H(W1, Z2, X11) ≥H(W1, Z2)

<a id="E331"></a>
**Equation E331 · PDF p.121 · low confidence**

**Original source text:** ⇒H(W1, Z2) ≥H(W1, Z2, X11) ≥H(W1, Z2)

![Original equation E331](assets/equations/E331.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E332"></a>
**Equation E332 · PDF p.121 · low confidence**

**Original source text:** ⇒H(W1, Z2, X11) = H(W1, Z2) (4.51)

![Original equation E332](assets/equations/E332.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H231"></a>
### 6. 证明H(W2, Z2, X22) = H(W2, Z2):
**English:** 6. ProofH(W2, Z2, X22) = H(W2, Z2):

<a id="S1346"></a>
**Original · PDF p.121:** H(W2, Z2) = H(W2) + H(Z2) = H(X22) + H(Z2) ≥H(Z2, X22) = H(W2, Z2, X22) ≥H(W2, Z2)
**English:** H(W2, Z2) = H(W2) + H(Z2) = H(X22) + H(Z2) ≥H(Z2, X22) = H(W2, Z2, X22) ≥H(W2, Z2)

<a id="E333"></a>
**Equation E333 · PDF p.121 · low confidence**

**Original source text:** ⇒H(W2, Z2) ≥H(W2, Z2, X22) ≥H(W2, Z2)

![Original equation E333](assets/equations/E333.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E334"></a>
**Equation E334 · PDF p.121 · low confidence**

**Original source text:** ⇒H(W2, Z2, X22) = H(W2, Z2) (4.52)

![Original equation E334](assets/equations/E334.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H232"></a>
### 7. 证明H(W1, Z1, X12) = H(W1, Z1):
**English:** 7. ProofH(W1, Z1, X12) = H(W1, Z1):

<a id="S1347"></a>
**Original · PDF p.121:** H(W1, Z1) = H(W1) + H(Z1) = H(X12) + H(Z1) ≥H(Z1, X12) = H(W1, Z1, X12) ≥H(W1, Z1)
**English:** H(W1, Z1) = H(W1) + H(Z1) = H(X12) + H(Z1) ≥H(Z1, X12) = H(W1, Z1, X12) ≥H(W1, Z1)

<a id="E335"></a>
**Equation E335 · PDF p.121 · low confidence**

**Original source text:** ⇒H(W1, Z1) ≥H(W1, Z1, X12) ≥H(W1, Z1)

![Original equation E335](assets/equations/E335.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E336"></a>
**Equation E336 · PDF p.121 · low confidence**

**Original source text:** ⇒H(W1, Z1, X12) = H(W1, Z1) (4.53)

![Original equation E336](assets/equations/E336.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H233"></a>
### 8. 证明H(W2, Z2, X12) = H(W2, Z2):
**English:** 8. ProofH(W2, Z2, X12) = H(W2, Z2):

<a id="S1348"></a>
**Original · PDF p.121:** H(W2, Z2) = H(W2) + H(Z2) = H(X12) + H(Z2)
**English:** H(W2, Z2) = H(W2) + H(Z2) = H(X12) + H(Z2)


<a id="pdf-page-122"></a>
## PDF page 122

<a id="S1349"></a>
**Original · PDF p.122:** ≥H(Z2, X12) = H(W2, Z2, X12) ≥H(W2, Z2)
**English:** ≥H(Z2, X12) = H(W2, Z2, X12) ≥H(W2, Z2)

<a id="E337"></a>
**Equation E337 · PDF p.122 · low confidence**

**Original source text:** ⇒H(W2, Z2) ≥H(W2, Z2, X12) ≥H(W2, Z2)

![Original equation E337](assets/equations/E337.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E338"></a>
**Equation E338 · PDF p.122 · low confidence**

**Original source text:** ⇒H(W2, Z2, X12) = H(W2, Z2) (4.54)

![Original equation E338](assets/equations/E338.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H234"></a>
### 9. 证明H(W1, Z2, X21) = H(W1, Z2):
**English:** 9. ProofH(W1, Z2, X21) = H(W1, Z2):

<a id="S1350"></a>
**Original · PDF p.122:** H(W1, Z2) = H(W1) + H(Z2) = H(X21) + H(Z2) ≥H(Z2, X21) = H(W1, Z2, X21) ≥H(W1, Z2)
**English:** H(W1, Z2) = H(W1) + H(Z2) = H(X21) + H(Z2) ≥H(Z2, X21) = H(W1, Z2, X21) ≥H(W1, Z2)

<a id="E339"></a>
**Equation E339 · PDF p.122 · low confidence**

**Original source text:** ⇒H(W1, Z2) ≥H(W1, Z2, X21) ≥H(W1, Z2)

![Original equation E339](assets/equations/E339.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E340"></a>
**Equation E340 · PDF p.122 · low confidence**

**Original source text:** ⇒H(W1, Z2, X21) = H(W1, Z2) (4.55)

![Original equation E340](assets/equations/E340.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="H235"></a>
### 10. 证明H(W2, Z1, X21) = H(W2, Z1):
**English:** 10. ProofH(W2, Z1, X21) = H(W2, Z1):

<a id="S1351"></a>
**Original · PDF p.122:** H(W2, Z1) = H(W2) + H(Z1) = H(X21) + H(Z1) ≥H(Z1, X21) = H(W2, Z1, X21) ≥H(W2, Z1)
**English:** H(W2, Z1) = H(W2) + H(Z1) = H(X21) + H(Z1) ≥H(Z1, X21) = H(W2, Z1, X21) ≥H(W2, Z1)

<a id="E341"></a>
**Equation E341 · PDF p.122 · low confidence**

**Original source text:** ⇒H(W2, Z1) ≥H(W2, Z1, X21) ≥H(W2, Z1)

![Original equation E341](assets/equations/E341.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E342"></a>
**Equation E342 · PDF p.122 · low confidence**

**Original source text:** ⇒H(W2, Z1, X21) = H(W2, Z1) (4.56)

![Original equation E342](assets/equations/E342.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1352"></a>
**Original · PDF p.122:** 由此可以发现，在该生成元对应的情况下，面点转换所依赖的十个面不等式在逆定理证 明中均严格取等，即这十个不等式是严格紧致的。 下面讨论(F1, F2) = (F, 0) 与(F1, F2) = (0, F) 的情况。 在(F1, F2) = (F, 0) 的情况下，面点转换中所采用的公式（4.34）、 （4.35）、 （4.37）、 （4.39）、 （4.41）会因H(W2) = 0 而简化为显然成立的非负性不等式，无需讨论其紧致性，而其 余不等式的紧致性证明与上述给出的完全一致。
**English:** In this case of mety-commation, it can be found that the 10 face variants on which face point conversion is based on are strictly equal in the reverse-mortal evidences of the 10 face variations, i.e., the 10 variations are strictly strict and strict in the reverse-remortal evidence. The following discussion (F1, F2 = (F, 0) = (F1, F2) and (F1, F2 = (0, F) = (0, F). In (F1, F2) = (F, F, 0) = (F, 0, 0) the formula used in face point conversions is , , , , , X would be simplified for the apparent non-ne negative diversity of H (W2) = 0, without the need to discuss its tightness, and the rigidity of the rest of the formula used in the formula is fully in the above given.


<a id="pdf-page-123"></a>
## PDF page 123

<a id="H236"></a>
### 第四章 两文件两用户完全异构情况下的安全性编码缓存研究
**English:** Chapter 4 Secure coded caching with two files and two users in the fully heterogeneous setting

<a id="S1353"></a>
**Original · PDF p.123:** 对于(F1, F2) = (0, F) 的情况，面点转换中所采用的公式（4.32）、 （4.33）、 （4.36）、 （4.38）、 （4.40）会因H(W1) = 0 而简化为显然成立的非负性不等式，同样无需证明其紧致性，而 其余不等式的证明与上述给出的完全一致。
**English:** For the case (F1, F2) = (0, F) (0, F) the formula , , , , , , , in the case of (F1, F2) = (0, F) is simplified to be a clearly established non-ne negative variable non-ne negative, which is apparently created by H(W1) = 0, and which is not required to prove its tightness, and the remaining proof of the difference is fully consistent with the above given. The remaining proof of the difference is fully consistent with the above given.

<a id="H237"></a>
### 4.6 本章小结
**English:** 4.6 Chapter summary

<a id="S1354"></a>
**Original · PDF p.123:** 本章研究了N = 2 个文件、K = 2 个用户完全异构情况下安全性编码缓存系统的 传输速率区域。在建立系统模型时，本章在传统编码缓存模型的基础上引入了信息论安 全约束，要求每个用户不能从本地缓存与中央服务器的传输信号中获取任何其未申请文 件的内容。通过对所有请求组合下的传输速率进行多目标线性规划，本章利用面点转换 方法求解出了描述该问题所对应的8 维多面锥体的三条生成元，并通过Benson 算法对 结果进行了验证，两种方法所得结果完全一致。 本章对三条生成元分别构造了满足确定性约束与安全性约束的编码缓存方案，并 给出了如何通过生成元的线性组合构造任意文件大小组合下的一般编码方案。此外，本 章推导并证明了该问题的平均传输速率为Raver = 3 max{F1,F2}+min{F1,F2}
**English:** This chapter examines the transmission rate range of N = 2 documents, and the safe coded buffer system in the context of the full isomeric of user safety code buffer systems in a total number of cases of the full isomer of user. In developing the system model, this chapter introduces the information theory-wide constraints based on traditional code cache models, which require that each user cannot obtain any unsolicited text from local caches and central server transmission signals. By multi-target linear planning of transmission rates under all requested combinations, this chapter uses face point conversions to solve the eight-dimensional multi-faced poly-com generation units corresponding to the problem, using the face point conversion method to solve the three generation units that describe the problem, and to validate the results through the Benson algorithm, the results of which are fully consistent with the two methods. For three generation elements, the chapter has constructed a coding programme to meet the constraints to determine and to secure bindings separately from local caches and security. It has given a generic coding scheme of how to construct any file size and group by producing a linear combination. Furthermore, this chapter is to de and demonstrated the average

<a id="H238"></a>
### 4 ，峰值传输速率
**English:** 4. 4. Pet 4 at peak transmission rate of transmission speed at a peak transmission rate of 4 peak ----peak ---peak at peak maximum at peak

<a id="S1355"></a>
**Original · PDF p.123:** 为Rworst = max{F1, F2}，并证明了为保证编码安全性，最优方案必须满足用户1 与用 户2 的缓存容量相等，即M1 = M2。本章还推导了描述该8 维锥体的十条紧致面不 等式，并验证了这些不等式在三条生成元对应的情况下均严格取等。上述结果验证了 Ravindrakumar 等人在文献[32] 中所给出的在文件大小相等且缓存容量相等的特殊情况 下，M = 1 时最小化峰值传输速率的最优解R = 1 的正确性。本章所得结论具有一定的 工程应用价值，在实际场景中可根据文件大小的具体情况选取生成元的线性组合系数， 灵活构造满足安全性要求的编码缓存方案。
**English:** This chapter also suggests the correctness of the 10 strict face-to-face equations describing the 8-dimensional cones, which are described 10 strict face-to-face differences, and confirms that these variations were strictly taken in three generation met by the same strict-equists. The results confirm that the linear combination factors that Ravindrakumar et al. others gave in the literature , in particular cases where the file size and the buffer capacity are equal in size, given by the best-quality solution R=R=1 for the minimum peak transmission rate of at the time of the minimum concentration of peak transmission rate of the peak transmission rate of R = 1 at , are the correct. The conclusions of this chapter have a certain engineering application, which in the actual scenario allows for a linear combination factor that can be selected to generate the met the safety requirement, and flexible construction of a code-can that meets the safety requirement, given the document size and size, in a realistic scenario, the result is of a certain engineering application, which can be a flexible to a code-de


<a id="pdf-page-124"></a>
## PDF page 124


<a id="pdf-page-125"></a>
## PDF page 125

<a id="H239"></a>
### 第五章总结与展望
**English:** Chapter 5 Conclusions and outlook

<a id="H240"></a>
### 5.1 总结
**English:** 5.1 Summary

<a id="S1356"></a>
**Original · PDF p.125:** 本文针对编码缓存问题中的异构场景进行了深入研究，主要完成了以下工作： 首先，本文研究了N = 3 个文件、K = 2 个用户完全异构情况下的编码缓存问题。 通过将编码缓存问题等价转化为网络编码问题，利用熵域的香农外边界作为替代，建 立了包含14 个变量的高维空间锥体模型。本文首先推导了描述该锥体的紧致不等式组， 并通过对称性分析将其扩展为完整的不等式表示。随后，采用cddlib 库中的对偶描述法 进行面点转换，成功求解出60 条极射线（生成元）。通过对称性约简，本文仅需构造其 中12 条极射线的编码方案，并给出了每条生成元对应的具体编码方案。理论分析表明， 通过生成元的线性组合构造的编码方案，无论是在最小化峰值传输速率、平均传输速率 还是考虑文件流行度的期望速率方面，均优于现有方案。 其次，本文研究了N = 2 个文件、K = 2 个用户完全异构情况下的安全性编码缓存问 题。在传统编码缓存模型的基础上，引入了信息论安全约束——每个用户不能获取其未 申请文件的任何信息。本文建立了包含8 个变量的高维空间锥体模型，推导了描述该锥体 的紧致不等式，并通过面点转换求解出三条生成元：[1, 1, 1, 1, 1, 1, 1, 1]、[1, 0, 1, 1, 1, 1, 1, 0] 与[0, 1, 1, 1, 0, 1, 1, 1]。本文为每条生成元构造了具体的编码方案，并证明了方案的可
**English:** This paper looks at the asyms of the encoded cache problem in depth, and has done the following work: First, it examines the code cache problem in the context of the complete isomeric as a complete asymonym of N = 3 documents and users. By converting the equivalent price of the code cache problem into a network code problem, using the ex-g-o-farm border of the entropononon’s ex-gown as an alternative, a high-dimensional spatial cones model was created with 14 variables. The paper first delines the tight-sized heteth-sized spatial cones that describe the conic cones of the conic with 14 variables. First, it delineates the tight-sized hemaxaxiope models, and expands them to full-sized heterogeneed codes by symmetric analyses. The theoretical analysis shows that the code formula of the linear models, whether at the lowest transmission rate, the average transmission rate (radioes, no more than the current version of the S-X1 user's of the security protocol This paper builds a high-dimensional space conic model with 8 variables, which builds a high-dimensional space cones model of the high-space cones with 8 variables, and which is derived by delineisting the tight variations that describe the conic, and by a face-point conversion to solve three generation units by which it solves through a face-point conversion and solves three generation units: , , and Z . This document constructs specific coding options for each generation meta. It constructs specific coding options for each generation meta. It also demonstrates that the options can be easily programmed and that they can be demonstrated that they can be easily solve three generation units: , [1, 0, 1, 1, 1, 1, 1, 0] and . This document builds a specific coding formula for each generation meta. This document, and demonstrates that each generation met a specific mod generation met to each generation met and demonstrates the program to which a

<a id="E343"></a>
**Equation E343 · PDF p.125 · low confidence**

**Original source text:** 3 max{F1, F2} +

![Original equation E343](assets/equations/E343.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1357"></a>
**Original · PDF p.125:** 达性与安全性。基于生成元，本文推导出平均传输速率为Raver = 1 4 (
**English:** Ada and safe. Based on the generator-e. Gene-e., this paper extras the average transmitting rate of average transmission rate at Raver = 1 4 (Raver = 1 4) (Raver = 1 4) (Raver = 1 4) based on the generator-gen-et, based on the generator-e. This function extrases the average transmitting rate of transmission rate at an average transport rate of Raver = 1 4 (Raver = 1 4) (Raver = 1 4 = 1 4) based on the generator-emission. This function extra extras the average transmission rate is derived from this extra rate (Raver = 1 4 (R = 1 4 = 1 4) based on the generation met rate based on the generation metr.

<a id="S1358"></a>
**Original · PDF p.125:** )
**English:** )

<a id="E344"></a>
**Equation E344 · PDF p.125 · low confidence**

**Original source text:** min{F1, F2}

![Original equation E344](assets/equations/E344.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1359"></a>
**Original · PDF p.125:** ，峰值传输速率为Rworst = max{F1, F2}，并证明了保证安全性的最优解需
**English:** , the peak transmission speed rate at Rworst =Max{F1, F2}, demonstrated the optimal resolution of the optimal need for safety assurance, demonstrated the optimal ex-opopus for safety assurance and safety assurance, demonstrated the optimal ex-opus need for safety assurance.

<a id="S1360"></a>
**Original · PDF p.125:** 满足两个用户的缓存容量相等。 综上所述，本文的研究表明，基于计算机辅助的多面体面点转换方法能够有效求解 小规模编码缓存问题的精确容量区域，所得到的生成元描述为构造一般情况下的编码方 案提供了系统化的理论框架。
**English:** In conclusion, the study here shows that computer-assisted multi-faced decent and decent point conversion methods based on computer-assisted multi-faced decent point conversion methods can effectively solve the precise capacity area of small-scale code cache problems, which is an accurate capacity area for solving small-scale code cache problems, and the resulting generation meta-meta description provides a systematic theoretical framework for system-system-system-based conceptual framework for constructing encomproms in general situations. The generation met to describe the generation meta-dems that provide a theoretical framework for constructing enprocing in general situations.

<a id="H241"></a>
### 5.2 展望
**English:** 5.2 Outlook

<a id="S1361"></a>
**Original · PDF p.125:** 尽管本文在编码缓存问题的异构场景研究中取得了一定的成果，但仍有许多值得深 入探索的方向：
**English:** Although the paper has produced some results in the asisosiosa scenario study of encoded cachings, although the paper has produced some results in the asisosortological landscape study of encoded cachings, there are many directions that are worth further exploring in the search for further exploration:

<a id="H242"></a>
### 1. 更大规模问题的求解：本文的研究局限于N = 3 个文件、K = 2 个用户和N = 2
**English:** 1. Sol solves larger-scale problem solver: The study of this paper is limited to N = 3 files, users and N = 2 N = 2 and N = 2 = 2 = 2 for N = 3 files, users and N = 2 N = 2 = 2 N = 3 files, users and N = 2 N = 2 = 2 N = 2 = 2 = 2 = 2 , and N = 2 = 2 = 2 .

<a id="S1362"></a>
**Original · PDF p.125:** 个文件、K = 2 个用户的场景。随着文件数与用户数的增加，变量个数呈指数级 增长，导致多面体维数急剧上升，现有计算能力难以直接求解。未来可探索更高 效的对称性约简方法，如利用群论对变量进行更精细的等价类划分，或开发基于 分布式计算的面点转换算法，将问题规模扩展至N = 3 个文件、K = 3 个用户或
**English:** As the number of files and the number of users increases, the number of variables increases exponentially, resulting in a sharp increase in the number of polyc face-over dimensions, which makes it difficult to solve the existing computing capacity difficult to solve directly. effective methods of symmetric approximate simplicity of the approximate appretistics are explored in the future, such as using group theory to make a more fine price equivalent classification of variables, or developing face-point conversion algorithms based on distributed method calculations to expand the problem scale to N = 3 files, users or 3 files, users or 3 files, users or X users or Xx users or 3 files, to expand the problem scale to N = 3 files, users or X users, or to develop a problem scale to N = 3 files, users or 3 files, a more effective method of applying group theory to more fine price equivalent classificationss of variables, or to develop a face-point conversion algorithm based on distributed calculations, to expand the problem scale to N = 3 files,


<a id="pdf-page-126"></a>
## PDF page 126

<a id="S1363"></a>
**Original · PDF p.126:** N = 4 个文件、K = 2 个用户等场景。此外，结合机器学习中的降维技术，或可 在高维空间中更高效地逼近帕累托前沿。
**English:** In addition, combined with the demo-drain-drain-drain technology of machine learning, it may be possible to move more efficiently to the Pareto frontier in high-dimensional space, possibly by moving more efficiently closer to the Pareto frontier in high-dimensional space.

<a id="H243"></a>
### 2. 非线性编码方案的探索：本文的研究基于线性编码框架，所得到的生成元均可通
**English:** 2. 非线性编码方案的探索：本文的研究基于线性编码框架，所得到的Generators均可通

<a id="S1364"></a>
**Original · PDF p.126:** 过线性编码方案实现。然而，已有研究表明在某些参数条件下（如N = K = 3， M = 2/3，R = 4/3），线性编码无法达到信息论最优，需借助非线性编码。因 此，将本文的计算机辅助方法扩展至非线性编码领域，探索熵空间中的非香农型 不等式约束，是一个极具挑战性的研究方向。这需要结合更复杂的熵不等式（如 Zhang-Yeung 不等式）与计算机代数系统进行联合优化。
**English:** However, studies have shown that linear codes cannot best achieve the information theory of information theory under certain parameters (e.g. N = , , , ) and cannot be line-coded in the bestest terms of information theory and require non-linear coding. As such, the computer-assisted methods of this paper are expanded to the non-linear coding field, exploring non-fline linen coding for non-fine-farm-types in entropy space, and the helium-segring of non-finin-farm-types in entropic space, is a challenging research direction. This requires a combination optimization with more complex entronanic variations (e.g. -Yeung variants) and computer algegeges systems.

<a id="H244"></a>
### 3. 完全异构情况下的隐私性问题：本文第四章研究了N = 2 个文件、K = 2 个用户
**English:** 3. in the fully heterogeneous setting的隐私性问题：本文第四章研究了N = 2 个文件、K = 2 个用户

<a id="S1365"></a>
**Original · PDF p.126:** 完全异构情况下的安全性编码缓存问题。除安全性约束外，隐私性问题同样受到 众多研究者的关注。隐私性要求每个用户不能从自身本地缓存内容与中央服务器 的传输信号中推断出其他用户所申请文件的索引。该问题可采用与本文类似的建 模与求解框架，通过引入隐私性互信息约束，利用面点转换方法求解对应的生成 元，进而构造满足隐私性要求的编码缓存方案，是一个值得深入研究的方向。
**English:** Privacy requires that each user cannot dediiable from the transmission signal of its own local cache content and the central server from the transmission signal from the central server. This question could be an area worth in-depth in-depth study by using a modeling and resolution framework similar to the present paper, which can use a model and resolution framework similar to the one requested by other users. By introducing privacy inter-information constraints, by introducing privacy inter-information constraints, by using face point conversion methods to solve the corresponding generation of the generation met by using a face point conversion method to solve the generation of the required element, using face point conversion to solve the corresponding generation of the element, and thus by using a face point conversion method to use the peer-to-pet message constraint, the creation of a code cache program that meets privacy requirements is a course that deserves further study.

<a id="S1366"></a>
**Original · PDF p.126:** 综上所述，编码缓存问题的研究仍处于快速发展阶段，从同构到异构、从线性到非 线性、从安全性到隐私性的演进路径蕴含着丰富的研究机会。本文的工作为后续研究提 供了方法论基础，期望未来能有更多突破性成果涌现。
**English:** In conclusion, the study of encode-cancer problems is still at a fast and developing stage, with rich research opportunities, ranging from hosisis to isomers, linear to non-linearistic, safety to privacy, and evolutionary paths from safety to privacy. The work in this paper provides a methodological basis for the follow-up study, which provides a methodological basis for the study, and expects more breakthrough results to emerge in the future.


<a id="pdf-page-127"></a>
## PDF page 127

<a id="S1367"></a>
**Original · PDF p.127:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1368"></a>
**Original · PDF p.127:** 基于对3.8 和3.9 的证明，利用文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程进行置换扩展，可得以下派生不等式：
**English:** Based on the certificates 3.8 and 3.9, the symmmetrical symmms of document indexes and user index symms of the indexes to documents and the user indexes to be used to expand the replacement extensions as shown in Example 3.3.2, using the process as ex 3.3.2, using the symmmsymmms of document index indexes and the symsymms of the user index, using the following derived variations: the following can be derived from the different variations:

<a id="E345"></a>
**Equation E345 · PDF p.127 · low confidence**

**Original source text:** M1 + R(3,1) ≥F3, M1 + R(3,2) ≥F3, M1 + R(3,3) ≥F3,

![Original equation E345](assets/equations/E345.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E346"></a>
**Equation E346 · PDF p.127 · low confidence**

**Original source text:** M2 + R(3,3) ≥F3, M2 + R(2,3) ≥F3, M2 + R(1,3) ≥F3,

![Original equation E346](assets/equations/E346.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E347"></a>
**Equation E347 · PDF p.127 · low confidence**

**Original source text:** M2 + R(2,2) ≥F2, M2 + R(3,2) ≥F2, M2 + R(1,2) ≥F2,

![Original equation E347](assets/equations/E347.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E348"></a>
**Equation E348 · PDF p.127 · low confidence**

**Original source text:** M1 + R(2,1) ≥F2, M1 + R(2,3) ≥F2, M1 + R(2,2) ≥F2,

![Original equation E348](assets/equations/E348.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E349"></a>
**Equation E349 · PDF p.127 · low confidence**

**Original source text:** M1 + R(1,3) ≥F1, M1 + R(1,2) ≥F1, M1 + R(1,1) ≥F1,

![Original equation E349](assets/equations/E349.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E350"></a>
**Equation E350 · PDF p.127 · low confidence**

**Original source text:** M2 + R(3,1) ≥F1, M2 + R(2,1) ≥F1, M2 + R(1,1) ≥F1

![Original equation E350](assets/equations/E350.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1369"></a>
**Original · PDF p.127:** 证明3.10后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程进行置 换扩展，可得以下派生不等式：
**English:** After certification 3.10, after certification 3.10, the symmmation and symmmms of the symmmetry of the document index based on the index to the document and the user index to the user, the replacement and extension of the process as ex 3.3.2 is applied to the process as shown in Example 3.3.2, after certification 3.1010, the following derived variations may be derived:

<a id="S1370"></a>
**Original · PDF p.127:** M1 + M2 + R(2,1) ≥F1 + F2, M1 + M2 + R(1,2) ≥F1 + F2, M1 + M2 + R(3,1) ≥F1 + F3, M1 + M2 + R(1,3) ≥F1 + F3, M1 + M2 + R(2,3) ≥F2 + F3, M1 + M2 + R(3,2) ≥F2 + F3
**English:** M1 + M2 + R(2,1) ≥F1 + F2, M1 + M2 + R(1,2) ≥F1 + F2, M1 + M2 + R(3,1) ≥F1 + F3, M1 + M2 + R(1,3) ≥F1 + F3, M1 + M2 + R(2,3) ≥F2 + F3, M1 + M2 + R(3,2) ≥F2 + F3

<a id="S1371"></a>
**Original · PDF p.127:** 证明后公式(3.11) 至(3.16)，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所 示流程进行置换扩展，可得以下派生不等式：
**English:** Procertation of the formula to , the formula to , the symmetability of symmetry based on the symmet symmetry and user indexes based on the index indexes to the document and the user index, which is expanded by replacement extensions to the process indicated in Example 3.3.3.2, using the following derivative variations: The following can be derived from the following derivative variations:

<a id="E351"></a>
**Equation E351 · PDF p.127 · low confidence**

**Original source text:** M2 + R(1,2) + R(2,1) ≥F1 + F2, M2 + R(1,1) + R(1,2) ≥F1 + F2, M2 + R(1,2) + R(3,1) ≥F1 + F2,

![Original equation E351](assets/equations/E351.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E352"></a>
**Equation E352 · PDF p.127 · low confidence**

**Original source text:** M2 + R(2,2) + R(3,1) ≥F1 + F2, M2 + R(1,1) + R(2,2) ≥F1 + F2, M2 + R(2,1) + R(2,2) ≥F1 + F2,

![Original equation E352](assets/equations/E352.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E353"></a>
**Equation E353 · PDF p.127 · low confidence**

**Original source text:** M2 + R(3,1) + R(3,2) ≥F1 + F2, M2 + R(1,1) + R(3,2) ≥F1 + F2, M2 + R(2,1) + R(3,2) ≥F1 + F2,

![Original equation E353](assets/equations/E353.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E354"></a>
**Equation E354 · PDF p.127 · low confidence**

**Original source text:** M1 + R(1,2) + R(2,3) ≥F1 + F2, M1 + R(1,1) + R(2,3) ≥F1 + F2, M1 + R(1,3) + R(2,3) ≥F1 + F2,

![Original equation E354](assets/equations/E354.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E355"></a>
**Equation E355 · PDF p.127 · low confidence**

**Original source text:** M1 + R(1,1) + R(2,2) ≥F1 + F2, M1 + R(1,2) + R(2,2) ≥F1 + F2, M1 + R(1,3) + R(2,2) ≥F1 + F2,

![Original equation E355](assets/equations/E355.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E356"></a>
**Equation E356 · PDF p.127 · low confidence**

**Original source text:** M1 + R(1,3) + R(2,1) ≥F1 + F2, M1 + R(1,1) + R(2,1) ≥F1 + F2, M1 + R(1,2) + R(2,1) ≥F1 + F2,

![Original equation E356](assets/equations/E356.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E357"></a>
**Equation E357 · PDF p.127 · low confidence**

**Original source text:** M1 + R(1,1) + R(3,2) ≥F1 + F3, M1 + R(1,3) + R(3,2) ≥F1 + F3, M1 + R(1,2) + R(3,2) ≥F1 + F3,

![Original equation E357](assets/equations/E357.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E358"></a>
**Equation E358 · PDF p.127 · low confidence**

**Original source text:** M1 + R(1,2) + R(3,1) ≥F1 + F3, M1 + R(1,3) + R(3,1) ≥F1 + F3, M1 + R(1,1) + R(3,1) ≥F1 + F3,

![Original equation E358](assets/equations/E358.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E359"></a>
**Equation E359 · PDF p.127 · low confidence**

**Original source text:** M1 + R(1,3) + R(3,3) ≥F1 + F3, M1 + R(1,1) + R(3,3) ≥F1 + F3, M1 + R(1,2) + R(3,3) ≥F1 + F3,

![Original equation E359](assets/equations/E359.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-128"></a>
## PDF page 128

<a id="E360"></a>
**Equation E360 · PDF p.128 · low confidence**

**Original source text:** M2 + R(2,1) + R(3,3) ≥F1 + F3, M2 + R(3,1) + R(3,3) ≥F1 + F3, M2 + R(1,1) + R(3,3) ≥F1 + F3,

![Original equation E360](assets/equations/E360.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E361"></a>
**Equation E361 · PDF p.128 · low confidence**

**Original source text:** M2 + R(1,1) + R(1,3) ≥F1 + F3, M2 + R(1,3) + R(3,1) ≥F1 + F3, M2 + R(1,3) + R(2,1) ≥F1 + F3,

![Original equation E361](assets/equations/E361.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E362"></a>
**Equation E362 · PDF p.128 · low confidence**

**Original source text:** M2 + R(2,1) + R(2,3) ≥F1 + F3, M2 + R(2,3) + R(3,1) ≥F1 + F3, M2 + R(1,1) + R(2,3) ≥F1 + F3,

![Original equation E362](assets/equations/E362.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E363"></a>
**Equation E363 · PDF p.128 · low confidence**

**Original source text:** M2 + R(1,2) + R(1,3) ≥F2 + F3, M2 + R(1,3) + R(3,2) ≥F2 + F3, M2 + R(1,3) + R(2,2) ≥F2 + F3,

![Original equation E363](assets/equations/E363.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E364"></a>
**Equation E364 · PDF p.128 · low confidence**

**Original source text:** M2 + R(1,2) + R(2,3) ≥F2 + F3, M2 + R(2,3) + R(3,2) ≥F2 + F3, M2 + R(2,2) + R(2,3) ≥F2 + F3,

![Original equation E364](assets/equations/E364.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E365"></a>
**Equation E365 · PDF p.128 · low confidence**

**Original source text:** M2 + R(3,2) + R(3,3) ≥F2 + F3, M2 + R(2,2) + R(3,3) ≥F2 + F3, M2 + R(1,2) + R(3,3) ≥F2 + F3,

![Original equation E365](assets/equations/E365.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E366"></a>
**Equation E366 · PDF p.128 · low confidence**

**Original source text:** M1 + R(2,1) + R(3,3) ≥F2 + F3, M1 + R(2,2) + R(3,3) ≥F2 + F3, M1 + R(2,3) + R(3,3) ≥F2 + F3,

![Original equation E366](assets/equations/E366.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E367"></a>
**Equation E367 · PDF p.128 · low confidence**

**Original source text:** M1 + R(2,2) + R(3,2) ≥F2 + F3, M1 + R(2,3) + R(3,2) ≥F2 + F3, M1 + R(2,1) + R(3,2) ≥F2 + F3,

![Original equation E367](assets/equations/E367.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E368"></a>
**Equation E368 · PDF p.128 · low confidence**

**Original source text:** M1 + R(2,2) + R(3,1) ≥F2 + F3, M1 + R(2,3) + R(3,1) ≥F2 + F3, M1 + R(2,1) + R(3,1) ≥F2 + F3

![Original equation E368](assets/equations/E368.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1372"></a>
**Original · PDF p.128:** 证明公式(3.17) 至(3.23) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所 示流程进行置换扩展，可得以下派生不等式：
**English:** After the formula to has been demonstrated formula to , the symmetymymymetry based on the symmet symmmetry and user index of the document based on the index of the document and the user index of the user, the replacement extension as ex-repl 3.3.2 is made to the process indicated in Example 3.3.2, and the following derivative variations may be obtained:

<a id="E369"></a>
**Equation E369 · PDF p.128 · low confidence**

**Original source text:** M1 + R(1,3) + R(2,3) + R(3,3) ≥F1 + F2 + F3, M1 + R(1,1) + R(2,3) + R(3,3) ≥F1 + F2 + F3,

![Original equation E369](assets/equations/E369.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E370"></a>
**Equation E370 · PDF p.128 · low confidence**

**Original source text:** M1 + R(1,2) + R(2,3) + R(3,3) ≥F1 + F2 + F3, M1 + R(1,2) + R(2,2) + R(3,3) ≥F1 + F2 + F3,

![Original equation E370](assets/equations/E370.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E371"></a>
**Equation E371 · PDF p.128 · low confidence**

**Original source text:** M1 + R(1,1) + R(2,2) + R(3,3) ≥F1 + F2 + F3, M1 + R(1,3) + R(2,2) + R(3,3) ≥F1 + F2 + F3,

![Original equation E371](assets/equations/E371.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E372"></a>
**Equation E372 · PDF p.128 · low confidence**

**Original source text:** M1 + R(1,1) + R(2,1) + R(3,3) ≥F1 + F2 + F3, M1 + R(1,2) + R(2,1) + R(3,3) ≥F1 + F2 + F3,

![Original equation E372](assets/equations/E372.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E373"></a>
**Equation E373 · PDF p.128 · low confidence**

**Original source text:** M1 + R(1,3) + R(2,1) + R(3,3) ≥F1 + F2 + F3, M1 + R(1,1) + R(2,3) + R(3,2) ≥F1 + F2 + F3,

![Original equation E373](assets/equations/E373.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E374"></a>
**Equation E374 · PDF p.128 · low confidence**

**Original source text:** M1 + R(1,2) + R(2,3) + R(3,2) ≥F1 + F2 + F3, M1 + R(1,3) + R(2,3) + R(3,2) ≥F1 + F2 + F3,

![Original equation E374](assets/equations/E374.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E375"></a>
**Equation E375 · PDF p.128 · low confidence**

**Original source text:** M1 + R(1,3) + R(2,2) + R(3,2) ≥F1 + F2 + F3, M1 + R(1,2) + R(2,2) + R(3,2) ≥F1 + F2 + F3,

![Original equation E375](assets/equations/E375.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E376"></a>
**Equation E376 · PDF p.128 · low confidence**

**Original source text:** M1 + R(1,1) + R(2,2) + R(3,2) ≥F1 + F2 + F3, M1 + R(1,2) + R(2,1) + R(3,2) ≥F1 + F2 + F3,

![Original equation E376](assets/equations/E376.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E377"></a>
**Equation E377 · PDF p.128 · low confidence**

**Original source text:** M1 + R(1,1) + R(2,1) + R(3,2) ≥F1 + F2 + F3, M1 + R(1,3) + R(2,1) + R(3,2) ≥F1 + F2 + F3,

![Original equation E377](assets/equations/E377.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E378"></a>
**Equation E378 · PDF p.128 · low confidence**

**Original source text:** M1 + R(1,3) + R(2,2) + R(3,1) ≥F1 + F2 + F3, M1 + R(1,1) + R(2,2) + R(3,1) ≥F1 + F2 + F3,

![Original equation E378](assets/equations/E378.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E379"></a>
**Equation E379 · PDF p.128 · low confidence**

**Original source text:** M1 + R(1,2) + R(2,2) + R(3,1) ≥F1 + F2 + F3, M1 + R(1,3) + R(2,1) + R(3,1) ≥F1 + F2 + F3,

![Original equation E379](assets/equations/E379.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E380"></a>
**Equation E380 · PDF p.128 · low confidence**

**Original source text:** M1 + R(1,2) + R(2,1) + R(3,1) ≥F1 + F2 + F3, M1 + R(1,1) + R(2,1) + R(3,1) ≥F1 + F2 + F3,

![Original equation E380](assets/equations/E380.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E381"></a>
**Equation E381 · PDF p.128 · low confidence**

**Original source text:** M1 + R(1,3) + R(2,3) + R(3,1) ≥F1 + F2 + F3, M1 + R(1,1) + R(2,3) + R(3,1) ≥F1 + F2 + F3,

![Original equation E381](assets/equations/E381.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1373"></a>
**Original · PDF p.128:** M1 + R(1,2) + R(2,3) + R(3,1) ≥F1 + F2 + F3,
**English:** M1 + R(1,2) + R(2,3) + R(3,1) ≥F1 + F2 + F3,

<a id="E382"></a>
**Equation E382 · PDF p.128 · low confidence**

**Original source text:** M2 + R(2,2) + R(3,1) + R(3,3) ≥F1 + F2 + F3, M2 + R(1,1) + R(2,2) + R(3,3) ≥F1 + F2 + F3,

![Original equation E382](assets/equations/E382.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E383"></a>
**Equation E383 · PDF p.128 · low confidence**

**Original source text:** M2 + R(2,1) + R(2,2) + R(3,3) ≥F1 + F2 + F3, M2 + R(1,2) + R(3,1) + R(3,3) ≥F1 + F2 + F3,

![Original equation E383](assets/equations/E383.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E384"></a>
**Equation E384 · PDF p.128 · low confidence**

**Original source text:** M2 + R(1,1) + R(1,2) + R(3,3) ≥F1 + F2 + F3, M2 + R(1,2) + R(2,1) + R(3,3) ≥F1 + F2 + F3,

![Original equation E384](assets/equations/E384.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E385"></a>
**Equation E385 · PDF p.128 · low confidence**

**Original source text:** M2 + R(2,1) + R(3,2) + R(3,3) ≥F1 + F2 + F3, M2 + R(1,1) + R(3,2) + R(3,3) ≥F1 + F2 + F3,

![Original equation E385](assets/equations/E385.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E386"></a>
**Equation E386 · PDF p.128 · low confidence**

**Original source text:** M2 + R(3,1) + R(3,2) + R(3,3) ≥F1 + F2 + F3, M2 + R(2,3) + R(3,1) + R(3,2) ≥F1 + F2 + F3,

![Original equation E386](assets/equations/E386.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E387"></a>
**Equation E387 · PDF p.128 · low confidence**

**Original source text:** M2 + R(2,1) + R(2,3) + R(3,2) ≥F1 + F2 + F3, M2 + R(1,1) + R(2,3) + R(3,2) ≥F1 + F2 + F3,

![Original equation E387](assets/equations/E387.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-129"></a>
## PDF page 129

<a id="S1374"></a>
**Original · PDF p.129:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="E388"></a>
**Equation E388 · PDF p.129 · low confidence**

**Original source text:** M2 + R(1,3) + R(3,1) + R(3,2) ≥F1 + F2 + F3, M2 + R(1,3) + R(2,1) + R(3,2) ≥F1 + F2 + F3,

![Original equation E388](assets/equations/E388.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E389"></a>
**Equation E389 · PDF p.129 · low confidence**

**Original source text:** M2 + R(1,1) + R(1,3) + R(3,2) ≥F1 + F2 + F3, M2 + R(1,3) + R(2,2) + R(3,1) ≥F1 + F2 + F3,

![Original equation E389](assets/equations/E389.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E390"></a>
**Equation E390 · PDF p.129 · low confidence**

**Original source text:** M2 + R(1,3) + R(2,1) + R(2,2) ≥F1 + F2 + F3, M2 + R(1,1) + R(1,3) + R(2,2) ≥F1 + F2 + F3,

![Original equation E390](assets/equations/E390.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E391"></a>
**Equation E391 · PDF p.129 · low confidence**

**Original source text:** M2 + R(1,2) + R(1,3) + R(3,1) ≥F1 + F2 + F3, M2 + R(1,2) + R(1,3) + R(2,1) ≥F1 + F2 + F3,

![Original equation E391](assets/equations/E391.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E392"></a>
**Equation E392 · PDF p.129 · low confidence**

**Original source text:** M2 + R(1,1) + R(1,2) + R(1,3) ≥F1 + F2 + F3, M2 + R(1,1) + R(2,2) + R(2,3) ≥F1 + F2 + F3,

![Original equation E392](assets/equations/E392.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E393"></a>
**Equation E393 · PDF p.129 · low confidence**

**Original source text:** M2 + R(2,1) + R(2,2) + R(2,3) ≥F1 + F2 + F3, M2 + R(2,2) + R(2,3) + R(3,1) ≥F1 + F2 + F3,

![Original equation E393](assets/equations/E393.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E394"></a>
**Equation E394 · PDF p.129 · low confidence**

**Original source text:** M2 + R(1,2) + R(2,3) + R(3,1) ≥F1 + F2 + F3, M2 + R(1,2) + R(2,1) + R(2,3) ≥F1 + F2 + F3,

![Original equation E394](assets/equations/E394.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1375"></a>
**Original · PDF p.129:** M2 + R(1,1) + R(1,2) + R(2,3) ≥F1 + F2 + F3
**English:** M2 + R(1,1) + R(1,2) + R(2,3) ≥F1 + F2 + F3

<a id="S1376"></a>
**Original · PDF p.129:** 证明公式(3.24) 至(3.25) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所 示流程进行置换扩展，可得以下派生不等式：
**English:** After the formula to has been demonstrated formula to , the symmetymymymetry based on the symmet symmmetry and user index of the document based on the index of the document and the user index of the user, the replacement extension as ex-repl 3.3.2 is made to the process indicated in Example 3.3.2, and the following derivative variations may be obtained:

<a id="E395"></a>
**Equation E395 · PDF p.129 · low confidence**

**Original source text:** M1 + M2 + R(3,2) + R(3,3) ≥F2 + 2F3, M1 + M2 + R(2,3) + R(3,3) ≥F2 + 2F3,

![Original equation E395](assets/equations/E395.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E396"></a>
**Equation E396 · PDF p.129 · low confidence**

**Original source text:** M1 + M2 + R(2,3) + R(3,2) ≥F2 + 2F3, M1 + M2 + R(2,2) + R(3,2) ≥2F2 + F3,

![Original equation E396](assets/equations/E396.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E397"></a>
**Equation E397 · PDF p.129 · low confidence**

**Original source text:** M1 + M2 + R(2,2) + R(2,3) ≥2F2 + F3, M1 + M2 + R(2,3) + R(3,2) ≥2F2 + F3,

![Original equation E397](assets/equations/E397.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E398"></a>
**Equation E398 · PDF p.129 · low confidence**

**Original source text:** M1 + M2 + R(1,1) + R(1,2) ≥2F1 + F2, M1 + M2 + R(1,1) + R(2,1) ≥2F1 + F2,

![Original equation E398](assets/equations/E398.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E399"></a>
**Equation E399 · PDF p.129 · low confidence**

**Original source text:** M1 + M2 + R(1,2) + R(2,1) ≥2F1 + F2, M1 + M2 + R(1,2) + R(2,2) ≥F1 + 2F2,

![Original equation E399](assets/equations/E399.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E400"></a>
**Equation E400 · PDF p.129 · low confidence**

**Original source text:** M1 + M2 + R(2,1) + R(2,2) ≥F1 + 2F2, M1 + M2 + R(1,2) + R(2,1) ≥F1 + 2F2,

![Original equation E400](assets/equations/E400.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E401"></a>
**Equation E401 · PDF p.129 · low confidence**

**Original source text:** M1 + M2 + R(1,3) + R(3,3) ≥F1 + 2F3, M1 + M2 + R(3,1) + R(3,3) ≥F1 + 2F3,

![Original equation E401](assets/equations/E401.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E402"></a>
**Equation E402 · PDF p.129 · low confidence**

**Original source text:** M1 + M2 + R(1,3) + R(3,1) ≥F1 + 2F3, M1 + M2 + R(1,1) + R(1,3) ≥2F1 + F3,

![Original equation E402](assets/equations/E402.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E403"></a>
**Equation E403 · PDF p.129 · low confidence**

**Original source text:** M1 + M2 + R(1,1) + R(3,1) ≥2F1 + F3, M1 + M2 + R(1,3) + R(3,1) ≥2F1 + F3

![Original equation E403](assets/equations/E403.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1377"></a>
**Original · PDF p.129:** 证明公式(3.26) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="E404"></a>
**Equation E404 · PDF p.129 · low confidence**

**Original source text:** M1 + 2M2 + R(2,1) + R(3,1) ≥2F1 + F2 + F3, 2M1 + M2 + R(1,2) + R(1,3) ≥2F1 + F2 + F3,

![Original equation E404](assets/equations/E404.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E405"></a>
**Equation E405 · PDF p.129 · low confidence**

**Original source text:** M1 + 2M2 + R(1,2) + R(3,2) ≥F1 + 2F2 + F3, 2M1 + M2 + R(2,1) + R(2,3) ≥F1 + 2F2 + F3,

![Original equation E405](assets/equations/E405.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E406"></a>
**Equation E406 · PDF p.129 · low confidence**

**Original source text:** 2M1 + M2 + R(3,1) + R(3,2) ≥F1 + F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,3) ≥F1 + F2 + 2F3

![Original equation E406](assets/equations/E406.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1378"></a>
**Original · PDF p.129:** 证明公式(3.27) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="E407"></a>
**Equation E407 · PDF p.129 · low confidence**

**Original source text:** M1 + M2 + 2R(1,1) + R(2,3) ≥2F1 + F2 + F3, M1 + M2 + 2R(1,1) + R(3,2) ≥2F1 + F2 + F3,

![Original equation E407](assets/equations/E407.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E408"></a>
**Equation E408 · PDF p.129 · low confidence**

**Original source text:** M1 + M2 + 2R(2,2) + R(3,1) ≥F1 + 2F2 + F3, M1 + M2 + R(1,3) + 2R(2,2) ≥F1 + 2F2 + F3,

![Original equation E408](assets/equations/E408.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E409"></a>
**Equation E409 · PDF p.129 · low confidence**

**Original source text:** M1 + M2 + R(2,1) + 2R(3,3) ≥F1 + F2 + 2F3, M1 + M2 + R(1,2) + 2R(3,3) ≥F1 + F2 + 2F3

![Original equation E409](assets/equations/E409.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-130"></a>
## PDF page 130

<a id="S1379"></a>
**Original · PDF p.130:** 证明3.28后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程进行置 换扩展，可得以下派生不等式：
**English:** After certification 3.28 has been demonstrated 3.28, the symmmetry and symmmet after the symmetry based on the index of the document and the index of the user based on the symmmetry of the document index and the user index of the user, the replacement and extension of the replacement process as shown in Example 3.3.2, the process as ex 3.3.2, the following derived variations may be derived:

<a id="E410"></a>
**Equation E410 · PDF p.130 · low confidence**

**Original source text:** M1 + M2 + R(1,3) + R(2,1) ≥2F1 + F2 + F3, M1 + M2 + R(1,2) + R(3,1) ≥2F1 + F2 + F3,

![Original equation E410](assets/equations/E410.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E411"></a>
**Equation E411 · PDF p.130 · low confidence**

**Original source text:** M1 + M2 + R(1,2) + R(2,3) ≥F1 + 2F2 + F3, M1 + M2 + R(2,1) + R(3,2) ≥F1 + 2F2 + F3,

![Original equation E411](assets/equations/E411.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="E412"></a>
**Equation E412 · PDF p.130 · low confidence**

**Original source text:** M1 + M2 + R(1,3) + R(3,2) ≥F1 + F2 + 2F3, M1 + M2 + R(2,3) + R(3,1) ≥F1 + F2 + 2F3

![Original equation E412](assets/equations/E412.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1380"></a>
**Original · PDF p.130:** 证明(3.29)-(3.48) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the demonstration of - - , the symmmetymymetry based on the symmet symmetry of the index indexes of the documents and user indexes of the user, following the process specified in Example 3.3.2, as ex 3.3.2, the replacement extension is extended to the following derived variations of different kinds: the following can be derived: the following derived variations: the following can be derived: the following derived variations:

<a id="S1381"></a>
**Original · PDF p.130:** M1 + M2 + R(2,1) + 2R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,2) + 2R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,3) + 2R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,3) + 2R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + 2R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + 2R(2,2) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + 2R(2,2) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + 2R(2,2) + R(3,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + 2R(2,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + 2R(2,2) + R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3,
**English:** M1 + M2 + R(2,1) + 2R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,2) + 2R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,3) + 2R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,3) + 2R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + 2R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + 2R(2,2) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + 2R(2,2) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + 2R(2,2) + R(3,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + 2R(2,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + 2R(2,2) + R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3,

<a id="S1382"></a>
**Original · PDF p.130:** M1 + M2 + R(2,1) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,2) + R(3,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,2) + R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,2) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,3) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,3) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,2) + R(2,3) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,3) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,2) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3,
**English:** M1 + M2 + R(2,1) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,2) + R(3,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,2) + R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,2) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,3) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,3) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,2) + R(2,3) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,3) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,2) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3,


<a id="pdf-page-131"></a>
## PDF page 131

<a id="S1383"></a>
**Original · PDF p.131:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1384"></a>
**Original · PDF p.131:** M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,2) + R(2,3) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,2) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,3) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,2) + R(2,3) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,2) + R(2,3) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,2) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,2) + R(2,3) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,3) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,2) + R(2,3) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,2) + R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,2) + R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,2) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,2) + R(2,3) + R(3,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,2) + R(3,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,3) + R(3,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,2) + R(2,3) + R(3,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,3) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(3,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,2) + R(3,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(3,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,1) ≥F1 + 2F2 + 2F3,
**English:** M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,2) + R(2,3) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,2) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,3) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,2) + R(2,3) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,2) + R(2,3) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,2) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,2) + R(2,3) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,3) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,2) + R(2,3) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,2) + R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,2) + R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,2) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,2) + R(2,3) + R(3,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,2) + R(3,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,3) + R(3,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,2) + R(2,3) + R(3,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,3) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(3,1) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,2) + R(3,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(3,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,1) ≥F1 + 2F2 + 2F3,


<a id="pdf-page-132"></a>
## PDF page 132

<a id="S1385"></a>
**Original · PDF p.132:** M1 + M2 + R(1,3) + R(2,3) + R(3,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥F1 + 2F2 + 2F3,
**English:** M1 + M2 + R(1,3) + R(2,3) + R(3,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥F1 + 2F2 + 2F3,

<a id="S1386"></a>
**Original · PDF p.132:** M1 + M2 + R(1,2) + 2R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + 2R(2,3) + R(3,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + 2R(2,3) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,2) + 2R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + 2R(2,3) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(3,2) + 2R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + 2R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,2) + 2R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,2) + 2R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,3) + 2R(3,3) ≥F1 + 2F2 + 2F3
**English:** M1 + M2 + R(1,2) + 2R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + 2R(2,3) + R(3,1) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + 2R(2,3) + R(3,2) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,2) + 2R(2,3) + R(3,1) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + 2R(2,3) + R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(3,2) + 2R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + 2R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(2,1) + R(2,2) + 2R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,2) + 2R(3,3) ≥F1 + 2F2 + 2F3, M1 + M2 + R(1,2) + R(2,3) + 2R(3,3) ≥F1 + 2F2 + 2F3

<a id="S1387"></a>
**Original · PDF p.132:** M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,3) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(2,2) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,2) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(2,1) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,1) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,3) + R(2,1) + R(2,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(2,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(2,1) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(2,1) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,3) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(2,2) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,2) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(2,1) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,1) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,3) + R(2,1) + R(2,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(2,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(2,1) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(2,1) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3,


<a id="pdf-page-133"></a>
## PDF page 133

<a id="S1388"></a>
**Original · PDF p.133:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1389"></a>
**Original · PDF p.133:** M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(2,1) + R(3,2) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,2) + R(2,1) + R(3,2) ≥2F1 + 2F2 + F3,

<a id="S1390"></a>
**Original · PDF p.133:** M1 + M2 + 2R(1,2) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + 2R(1,2) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3,

<a id="S1391"></a>
**Original · PDF p.133:** M1 + M2 + R(1,2) + R(1,3) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,2) + R(1,3) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3,

<a id="S1392"></a>
**Original · PDF p.133:** M1 + M2 + 2R(1,2) + R(2,1) + R(2,3) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + 2R(1,2) + R(2,1) + R(2,3) ≥2F1 + 2F2 + F3,

<a id="S1393"></a>
**Original · PDF p.133:** M1 + M2 + R(1,1) + R(2,2) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,1) + R(2,2) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3,

<a id="S1394"></a>
**Original · PDF p.133:** M1 + M2 + 2R(1,1) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + 2R(1,1) + R(2,2) + R(2,3) ≥2F1 + 2F2 + F3,

<a id="S1395"></a>
**Original · PDF p.133:** M1 + M2 + R(1,2) + R(2,2) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,2) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,2) + R(2,2) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,2) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3,

<a id="S1396"></a>
**Original · PDF p.133:** M1 + M2 + R(1,1) + 2R(1,2) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + 2R(1,1) + R(1,2) + R(2,3) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,1) + 2R(1,2) + R(2,3) ≥2F1 + 2F2 + F3, M1 + M2 + 2R(1,1) + R(1,2) + R(2,3) ≥2F1 + 2F2 + F3,

<a id="S1397"></a>
**Original · PDF p.133:** M1 + M2 + R(1,1) + R(1,2) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,1) + R(1,2) + R(2,3) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3,

<a id="S1398"></a>
**Original · PDF p.133:** M1 + M2 + 2R(1,2) + R(2,1) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + 2R(1,2) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + 2R(1,2) + R(2,1) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + 2R(1,2) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3,

<a id="S1399"></a>
**Original · PDF p.133:** M1 + M2 + R(1,2) + R(1,3) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,2) + R(1,3) + R(2,2) + R(3,1) ≥2F1 + 2F2 + F3,

<a id="S1400"></a>
**Original · PDF p.133:** M1 + M2 + R(1,3) + 2R(2,1) + R(2,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(1,3) + 2R(2,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,3) + 2R(2,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,1) + 2R(2,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + 2R(2,2) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + 2R(2,2) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + 2R(2,2) + R(3,1) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,3) + 2R(2,1) + R(2,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(1,3) + 2R(2,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,3) + 2R(2,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,1) + 2R(2,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + 2R(2,2) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + 2R(2,2) + R(3,1) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + 2R(2,2) + R(3,1) ≥2F1 + 2F2 + F3,

<a id="S1401"></a>
**Original · PDF p.133:** M1 + M2 + R(1,1) + R(1,3) + R(2,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,3) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,1) + R(1,3) + R(2,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,3) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3,


<a id="pdf-page-134"></a>
## PDF page 134

<a id="S1402"></a>
**Original · PDF p.134:** M1 + M2 + 2R(1,1) + R(2,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + 2R(2,1) + R(3,2) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + 2R(1,1) + R(2,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + 2R(2,1) + R(3,2) ≥2F1 + 2F2 + F3,

<a id="S1403"></a>
**Original · PDF p.134:** M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,3) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3,

<a id="S1404"></a>
**Original · PDF p.134:** M1 + M2 + 2R(1,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + 2R(1,1) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3,

<a id="S1405"></a>
**Original · PDF p.134:** M1 + M2 + R(1,3) + R(2,2) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,3) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,1) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,3) + R(2,2) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(1,3) + R(2,2) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,1) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3,

<a id="S1406"></a>
**Original · PDF p.134:** M1 + M2 + R(1,2) + 2R(2,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + 2R(2,1) + R(3,2) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,2) + 2R(2,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + 2R(2,1) + R(3,2) ≥2F1 + 2F2 + F3,

<a id="S1407"></a>
**Original · PDF p.134:** M1 + M2 + R(1,1) + R(1,2) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3,
**English:** M1 + M2 + R(1,1) + R(1,2) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,3) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + 2F2 + F3, M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3,

<a id="S1408"></a>
**Original · PDF p.134:** M1 + M2 + 2R(1,1) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3
**English:** M1 + M2 + 2R(1,1) + R(2,3) + R(3,2) ≥2F1 + 2F2 + F3

<a id="S1409"></a>
**Original · PDF p.134:** M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + F2 + 2F3,

<a id="S1410"></a>
**Original · PDF p.134:** M1 + M2 + 2R(1,1) + R(2,3) + R(3,2) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + 2R(1,1) + R(2,3) + R(3,2) ≥2F1 + F2 + 2F3,

<a id="S1411"></a>
**Original · PDF p.134:** M1 + M2 + R(1,3) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(2,3) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + R(1,3) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(2,3) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + F2 + 2F3,

<a id="S1412"></a>
**Original · PDF p.134:** M1 + M2 + 2R(1,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + 2R(1,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3,

<a id="S1413"></a>
**Original · PDF p.134:** M1 + M2 + R(1,3) + R(2,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,3) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,3) + R(3,1) + R(3,2) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + R(1,3) + R(2,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,3) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,3) + R(3,1) + R(3,2) ≥2F1 + F2 + 2F3,

<a id="S1414"></a>
**Original · PDF p.134:** M1 + M2 + 2R(1,1) + R(1,3) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + 2R(1,3) + R(3,2) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + 2R(1,1) + R(1,3) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + 2R(1,3) + R(3,2) ≥2F1 + F2 + 2F3,


<a id="pdf-page-135"></a>
## PDF page 135

<a id="S1415"></a>
**Original · PDF p.135:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1416"></a>
**Original · PDF p.135:** M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,2) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,2) ≥2F1 + F2 + 2F3,

<a id="S1417"></a>
**Original · PDF p.135:** M1 + M2 + 2R(1,3) + R(3,1) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + 2R(1,3) + R(2,1) + R(3,2) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + 2R(1,3) + R(3,1) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + 2R(1,3) + R(2,1) + R(3,2) ≥2F1 + F2 + 2F3,

<a id="S1418"></a>
**Original · PDF p.135:** M1 + M2 + R(1,1) + R(1,3) + R(2,3) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,3) + R(2,1) + R(3,2) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + R(1,1) + R(1,3) + R(2,3) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(2,3) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,3) + R(2,1) + R(3,2) ≥2F1 + F2 + 2F3,

<a id="S1419"></a>
**Original · PDF p.135:** M1 + M2 + R(1,2) + 2R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + 2R(3,1) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + R(1,2) + 2R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + 2R(3,1) ≥2F1 + F2 + 2F3,

<a id="S1420"></a>
**Original · PDF p.135:** M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,3) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(2,1) + R(3,3) ≥2F1 + F2 + 2F3,

<a id="S1421"></a>
**Original · PDF p.135:** M1 + M2 + 2R(1,3) + R(2,1) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + 2R(1,3) + R(2,1) + R(3,3) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + 2R(1,3) + R(2,1) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + 2R(1,3) + R(2,1) + R(3,3) ≥2F1 + F2 + 2F3,

<a id="S1422"></a>
**Original · PDF p.135:** M1 + M2 + R(1,1) + R(1,3) + R(2,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,1) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,3) + R(2,1) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(2,3) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,3) + R(2,3) + R(3,1) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + R(1,1) + R(1,3) + R(2,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,1) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,3) + R(2,1) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(2,3) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,3) + R(2,3) + R(3,1) ≥2F1 + F2 + 2F3,

<a id="S1423"></a>
**Original · PDF p.135:** M1 + M2 + R(1,2) + R(2,3) + 2R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,3) + 2R(3,1) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + R(1,2) + R(2,3) + 2R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,3) + 2R(3,1) ≥2F1 + F2 + 2F3,

<a id="S1424"></a>
**Original · PDF p.135:** M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,1) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,1) ≥2F1 + F2 + 2F3,

<a id="S1425"></a>
**Original · PDF p.135:** M1 + M2 + R(1,1) + R(2,3) + 2R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + 2R(1,1) + R(2,3) + R(3,1) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + R(1,1) + R(2,3) + 2R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + 2R(1,1) + R(2,3) + R(3,1) ≥2F1 + F2 + 2F3,

<a id="S1426"></a>
**Original · PDF p.135:** M1 + M2 + R(1,1) + R(1,2) + R(2,3) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(2,3) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + R(1,1) + R(1,2) + R(2,3) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(2,3) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3,


<a id="pdf-page-136"></a>
## PDF page 136

<a id="S1427"></a>
**Original · PDF p.136:** M1 + M2 + 2R(1,1) + R(2,3) + R(3,3) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + 2R(1,1) + R(2,3) + R(3,3) ≥2F1 + F2 + 2F3,

<a id="S1428"></a>
**Original · PDF p.136:** M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,3) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,3) + R(2,3) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,3) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,1) + R(2,3) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(2,3) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,1) + R(2,3) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(2,3) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(3,1) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3,
**English:** M1 + M2 + R(1,2) + R(2,1) + R(2,3) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,3) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,3) + R(2,3) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,3) + R(3,1) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,1) + R(2,3) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(2,3) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,1) + R(2,3) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + R(2,3) + R(3,1) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(1,3) + R(3,1) + R(3,2) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + F2 + 2F3,

<a id="S1429"></a>
**Original · PDF p.136:** M1 + M2 + R(1,2) + R(3,1) + 2R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + 2R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,1) + 2R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + 2R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + 2R(3,3) ≥2F1 + F2 + 2F3
**English:** M1 + M2 + R(1,2) + R(3,1) + 2R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(1,2) + 2R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,1) + R(2,1) + 2R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,2) + R(2,1) + 2R(3,3) ≥2F1 + F2 + 2F3, M1 + M2 + R(1,3) + R(2,1) + 2R(3,3) ≥2F1 + F2 + 2F3

<a id="S1430"></a>
**Original · PDF p.136:** 证明证明(3.49) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the demonstration of has been demonstrated, the symmetability based on the symmetability of the index and the user index of the user index based on the document index of the document and the symmetmmet symmet based on the , the replacement extension as shown in Example 3.3.2, the process as ex 3.3.2, the replacement extension is expanded to the following derived variations of different variations:

<a id="S1431"></a>
**Original · PDF p.136:** 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) ≥3F1 + F2 + F3, M1 + 2M2 + R(1,1) + R(2,1) + R(3,1) ≥3F1 + F2 + F3, M1 + 2M2 + R(1,2) + R(2,2) + R(3,2) ≥F1 + 3F2 + F3, 2M1 + M2 + R(2,1) + R(2,2) + R(2,3) ≥F1 + 3F2 + F3, 2M1 + M2 + R(3,1) + R(3,2) + R(3,3) ≥F1 + F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,3) + R(3,3) ≥F1 + F2 + 3F3
**English:** 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) ≥3F1 + F2 + F3, M1 + 2M2 + R(1,1) + R(2,1) + R(3,1) ≥3F1 + F2 + F3, M1 + 2M2 + R(1,2) + R(2,2) + R(3,2) ≥F1 + 3F2 + F3, 2M1 + M2 + R(2,1) + R(2,2) + R(2,3) ≥F1 + 3F2 + F3, 2M1 + M2 + R(3,1) + R(3,2) + R(3,3) ≥F1 + F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,3) + R(3,3) ≥F1 + F2 + 3F3

<a id="S1432"></a>
**Original · PDF p.136:** 证明公式(3.50)-(3.55) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示 流程进行置换扩展，可得以下派生不等式：
**English:** After the formula eviding the formula - - , after the formula has been demonstrated , the symmmetymymms based on the index of documents and the symmms of the index of the user index, as ex. 3.3.2, the process is expanded to the process as shown in Example 3.3.2, and the following derived variations can be obtained: the following derived variations:

<a id="S1433"></a>
**Original · PDF p.136:** M1 + 2M2 + R(1,3) + R(2,3) + 2R(3,2) ≥F1 + 3F2 + 2F3,
**English:** M1 + 2M2 + R(1,3) + R(2,3) + 2R(3,2) ≥F1 + 3F2 + 2F3,


<a id="pdf-page-137"></a>
## PDF page 137

<a id="S1434"></a>
**Original · PDF p.137:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1435"></a>
**Original · PDF p.137:** M1 + 2M2 + R(1,3) + 2R(2,2) + R(2,3) ≥F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + 2R(2,2) + R(3,2) ≥F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,2) + 2R(3,2) ≥F1 + 3F2 + 2F3,
**English:** M1 + 2M2 + R(1,3) + 2R(2,2) + R(2,3) ≥F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + 2R(2,2) + R(3,2) ≥F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,2) + 2R(3,2) ≥F1 + 3F2 + 2F3,

<a id="S1436"></a>
**Original · PDF p.137:** M1 + 2M2 + R(1,2) + R(2,2) + R(2,3) + R(3,2) ≥F1 + 3F2 + 2F3, M1 + 2M2 + R(1,2) + R(2,2) + R(3,2) + R(3,3) ≥F1 + 3F2 + 2F3, 2M1 + M2 + R(2,1) + R(2,2) + R(2,3) + R(3,3) ≥F1 + 3F2 + 2F3, 2M1 + M2 + R(2,1) + R(2,2) + R(2,3) + R(3,2) ≥F1 + 3F2 + 2F3,
**English:** M1 + 2M2 + R(1,2) + R(2,2) + R(2,3) + R(3,2) ≥F1 + 3F2 + 2F3, M1 + 2M2 + R(1,2) + R(2,2) + R(3,2) + R(3,3) ≥F1 + 3F2 + 2F3, 2M1 + M2 + R(2,1) + R(2,2) + R(2,3) + R(3,3) ≥F1 + 3F2 + 2F3, 2M1 + M2 + R(2,1) + R(2,2) + R(2,3) + R(3,2) ≥F1 + 3F2 + 2F3,

<a id="S1437"></a>
**Original · PDF p.137:** 2M1 + M2 + R(2,2) + 2R(2,3) + R(3,1) ≥F1 + 3F2 + 2F3, 2M1 + M2 + 2R(2,2) + R(2,3) + R(3,1) ≥F1 + 3F2 + 2F3, 2M1 + M2 + 2R(2,2) + R(3,1) + R(3,2) ≥F1 + 3F2 + 2F3, 2M1 + M2 + 2R(2,3) + R(3,1) + R(3,2) ≥F1 + 3F2 + 2F3, M1 + 2M2 + R(1,2) + R(3,2) + 2R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,3) + 2R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + 2R(2,3) + R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + 2R(2,3) + R(3,2) ≥F1 + 2F2 + 3F3,
**English:** 2M1 + M2 + R(2,2) + 2R(2,3) + R(3,1) ≥F1 + 3F2 + 2F3, 2M1 + M2 + 2R(2,2) + R(2,3) + R(3,1) ≥F1 + 3F2 + 2F3, 2M1 + M2 + 2R(2,2) + R(3,1) + R(3,2) ≥F1 + 3F2 + 2F3, 2M1 + M2 + 2R(2,3) + R(3,1) + R(3,2) ≥F1 + 3F2 + 2F3, M1 + 2M2 + R(1,2) + R(3,2) + 2R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,3) + 2R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + 2R(2,3) + R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + 2R(2,3) + R(3,2) ≥F1 + 2F2 + 3F3,

<a id="S1438"></a>
**Original · PDF p.137:** M1 + 2M2 + R(1,3) + R(2,3) + R(3,2) + R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,2) + R(2,3) + R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(2,3) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 3F3,
**English:** M1 + 2M2 + R(1,3) + R(2,3) + R(3,2) + R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,2) + R(2,3) + R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(2,3) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 3F3,

<a id="S1439"></a>
**Original · PDF p.137:** 2M1 + M2 + R(2,1) + R(2,3) + 2R(3,2) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(2,1) + 2R(3,2) + R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(2,1) + R(3,2) + 2R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(2,1) + R(2,3) + 2R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(3,1) + 2R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(3,1) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + 2R(3,1) + R(3,3) ≥F1 + 2F2 + 3F3,
**English:** 2M1 + M2 + R(2,1) + R(2,3) + 2R(3,2) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(2,1) + 2R(3,2) + R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(2,1) + R(3,2) + 2R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(2,1) + R(2,3) + 2R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(3,1) + 2R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(3,1) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + 2R(3,1) + R(3,3) ≥F1 + 2F2 + 3F3,

<a id="S1440"></a>
**Original · PDF p.137:** 2M1 + M2 + R(1,1) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(1,3) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 3F3,
**English:** 2M1 + M2 + R(1,1) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 3F3, 2M1 + M2 + R(1,3) + R(3,1) + R(3,2) + R(3,3) ≥F1 + 2F2 + 3F3,

<a id="S1441"></a>
**Original · PDF p.137:** M1 + 2M2 + 2R(1,3) + R(2,1) + R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,1) + 2R(3,3) ≥F1 + 2F2 + 3F3,
**English:** M1 + 2M2 + 2R(1,3) + R(2,1) + R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,1) + 2R(3,3) ≥F1 + 2F2 + 3F3,


<a id="pdf-page-138"></a>
## PDF page 138

<a id="S1442"></a>
**Original · PDF p.138:** M1 + 2M2 + R(2,1) + R(3,1) + 2R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + 2R(1,3) + R(2,1) + R(3,1) ≥F1 + 2F2 + 3F3,
**English:** M1 + 2M2 + R(2,1) + R(3,1) + 2R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + 2R(1,3) + R(2,1) + R(3,1) ≥F1 + 2F2 + 3F3,

<a id="S1443"></a>
**Original · PDF p.138:** M1 + 2M2 + R(1,1) + R(1,3) + R(2,3) + R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,3) + R(3,1) + R(3,3) ≥F1 + 2F2 + 3F3,
**English:** M1 + 2M2 + R(1,1) + R(1,3) + R(2,3) + R(3,3) ≥F1 + 2F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,3) + R(3,1) + R(3,3) ≥F1 + 2F2 + 3F3,

<a id="S1444"></a>
**Original · PDF p.138:** 2M1 + M2 + 2R(1,1) + R(3,1) + R(3,2) ≥3F1 + F2 + 2F3, 2M1 + M2 + 2R(1,3) + R(3,1) + R(3,2) ≥3F1 + F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,3) + R(3,2) ≥3F1 + F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,3) + R(3,2) ≥3F1 + F2 + 2F3,
**English:** 2M1 + M2 + 2R(1,1) + R(3,1) + R(3,2) ≥3F1 + F2 + 2F3, 2M1 + M2 + 2R(1,3) + R(3,1) + R(3,2) ≥3F1 + F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,3) + R(3,2) ≥3F1 + F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,3) + R(3,2) ≥3F1 + F2 + 2F3,

<a id="S1445"></a>
**Original · PDF p.138:** 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(3,1) ≥3F1 + F2 + 2F3, 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(3,3) ≥3F1 + F2 + 2F3, M1 + 2M2 + R(1,1) + R(2,1) + R(3,1) + R(3,3) ≥3F1 + F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + R(2,1) + R(3,1) ≥3F1 + F2 + 2F3,
**English:** 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(3,1) ≥3F1 + F2 + 2F3, 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(3,3) ≥3F1 + F2 + 2F3, M1 + 2M2 + R(1,1) + R(2,1) + R(3,1) + R(3,3) ≥3F1 + F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + R(2,1) + R(3,1) ≥3F1 + F2 + 2F3,

<a id="S1446"></a>
**Original · PDF p.138:** M1 + 2M2 + R(1,3) + R(2,3) + 2R(3,1) ≥3F1 + F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,3) ≥3F1 + F2 + 2F3, M1 + 2M2 + R(1,1) + R(2,3) + 2R(3,1) ≥3F1 + F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(2,3) + R(3,1) ≥3F1 + F2 + 2F3,
**English:** M1 + 2M2 + R(1,3) + R(2,3) + 2R(3,1) ≥3F1 + F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,3) ≥3F1 + F2 + 2F3, M1 + 2M2 + R(1,1) + R(2,3) + 2R(3,1) ≥3F1 + F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(2,3) + R(3,1) ≥3F1 + F2 + 2F3,

<a id="S1447"></a>
**Original · PDF p.138:** M1 + 2M2 + R(1,1) + R(1,2) + R(2,1) + R(3,1) ≥3F1 + 2F2 + F3, M1 + 2M2 + R(1,1) + R(2,1) + R(2,2) + R(3,1) ≥3F1 + 2F2 + F3,
**English:** M1 + 2M2 + R(1,1) + R(1,2) + R(2,1) + R(3,1) ≥3F1 + 2F2 + F3, M1 + 2M2 + R(1,1) + R(2,1) + R(2,2) + R(3,1) ≥3F1 + 2F2 + F3,

<a id="S1448"></a>
**Original · PDF p.138:** M1 + 2M2 + R(1,2) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + F3, M1 + 2M2 + 2R(1,1) + R(1,2) + R(3,2) ≥3F1 + 2F2 + F3, M1 + 2M2 + 2R(1,1) + R(2,1) + R(3,2) ≥3F1 + 2F2 + F3, M1 + 2M2 + R(1,1) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + F3,
**English:** M1 + 2M2 + R(1,2) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + F3, M1 + 2M2 + 2R(1,1) + R(1,2) + R(3,2) ≥3F1 + 2F2 + F3, M1 + 2M2 + 2R(1,1) + R(2,1) + R(3,2) ≥3F1 + 2F2 + F3, M1 + 2M2 + R(1,1) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + F3,

<a id="S1449"></a>
**Original · PDF p.138:** 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) ≥3F1 + 2F2 + F3, 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,2) ≥3F1 + 2F2 + F3,
**English:** 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) ≥3F1 + 2F2 + F3, 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,2) ≥3F1 + 2F2 + F3,

<a id="S1450"></a>
**Original · PDF p.138:** 2M1 + M2 + 2R(1,1) + R(2,1) + R(2,3) ≥3F1 + 2F2 + F3, 2M1 + M2 + 2R(1,2) + R(2,1) + R(2,3) ≥3F1 + 2F2 + F3, 2M1 + M2 + R(1,1) + 2R(1,2) + R(2,3) ≥3F1 + 2F2 + F3, 2M1 + M2 + 2R(1,1) + R(1,2) + R(2,3) ≥3F1 + 2F2 + F3,
**English:** 2M1 + M2 + 2R(1,1) + R(2,1) + R(2,3) ≥3F1 + 2F2 + F3, 2M1 + M2 + 2R(1,2) + R(2,1) + R(2,3) ≥3F1 + 2F2 + F3, 2M1 + M2 + R(1,1) + 2R(1,2) + R(2,3) ≥3F1 + 2F2 + F3, 2M1 + M2 + 2R(1,1) + R(1,2) + R(2,3) ≥3F1 + 2F2 + F3,

<a id="S1451"></a>
**Original · PDF p.138:** M1 + 2M2 + R(1,2) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 3F2 + F3, M1 + 2M2 + R(1,1) + R(1,2) + R(2,2) + R(3,2) ≥2F1 + 3F2 + F3,
**English:** M1 + 2M2 + R(1,2) + R(2,1) + R(2,2) + R(3,2) ≥2F1 + 3F2 + F3, M1 + 2M2 + R(1,1) + R(1,2) + R(2,2) + R(3,2) ≥2F1 + 3F2 + F3,

<a id="S1452"></a>
**Original · PDF p.138:** M1 + 2M2 + R(1,2) + 2R(2,2) + R(3,1) ≥2F1 + 3F2 + F3,
**English:** M1 + 2M2 + R(1,2) + 2R(2,2) + R(3,1) ≥2F1 + 3F2 + F3,


<a id="pdf-page-139"></a>
## PDF page 139

<a id="S1453"></a>
**Original · PDF p.139:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1454"></a>
**Original · PDF p.139:** M1 + 2M2 + 2R(1,2) + R(2,2) + R(3,1) ≥2F1 + 3F2 + F3, M1 + 2M2 + 2R(1,2) + R(2,1) + R(3,1) ≥2F1 + 3F2 + F3, M1 + 2M2 + R(2,1) + 2R(2,2) + R(3,1) ≥2F1 + 3F2 + F3,
**English:** M1 + 2M2 + 2R(1,2) + R(2,2) + R(3,1) ≥2F1 + 3F2 + F3, M1 + 2M2 + 2R(1,2) + R(2,1) + R(3,1) ≥2F1 + 3F2 + F3, M1 + 2M2 + R(2,1) + 2R(2,2) + R(3,1) ≥2F1 + 3F2 + F3,

<a id="S1455"></a>
**Original · PDF p.139:** 2M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(2,3) ≥2F1 + 3F2 + F3, 2M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(2,3) ≥2F1 + 3F2 + F3,
**English:** 2M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(2,3) ≥2F1 + 3F2 + F3, 2M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(2,3) ≥2F1 + 3F2 + F3,

<a id="S1456"></a>
**Original · PDF p.139:** 2M1 + M2 + R(1,3) + 2R(2,1) + R(2,2) ≥2F1 + 3F2 + F3, 2M1 + M2 + R(1,3) + R(2,1) + 2R(2,2) ≥2F1 + 3F2 + F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,1) ≥2F1 + 3F2 + F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,2) ≥2F1 + 3F2 + F3
**English:** 2M1 + M2 + R(1,3) + 2R(2,1) + R(2,2) ≥2F1 + 3F2 + F3, 2M1 + M2 + R(1,3) + R(2,1) + 2R(2,2) ≥2F1 + 3F2 + F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,1) ≥2F1 + 3F2 + F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,2) ≥2F1 + 3F2 + F3

<a id="S1457"></a>
**Original · PDF p.139:** 在完成证明3.56到3.70，对这所有的公式根据文件索引对称性和用户索引对称性，按 例3.3.2 所示流程进行置换扩展，可得以下派生不等式：
**English:** At the completion of certificates 3.56 to 3.70, at the completion of certificates 3.56 to 3.70, all these formulas are symmet according to the index of the document and the index symmmet according to the symmet according to the index of the document and the index of the user to the user, and the replacement extension of the process shown in Example 3.33.2 to the following derived variations of different kinds, as follows:

<a id="S1458"></a>
**Original · PDF p.139:** M1 + 2M2 + R(1,2) + 2R(2,3) + R(3,1) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,1) + 2R(2,3) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,1) + R(1,2) + 2R(2,3) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,1) + 2R(2,3) + R(3,2) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,1) + R(1,2) + 2R(2,3) + R(3,2) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + 2R(2,3) + R(3,1) + R(3,2) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + 2R(1,3) + R(2,1) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + 2R(1,3) + R(2,1) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + 2R(1,3) + R(2,1) + R(3,1) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + 2R(1,3) + R(2,1) + R(3,1) + R(3,2) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,1) + R(3,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(1,3) + R(2,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(2,1) + R(3,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3,
**English:** M1 + 2M2 + R(1,2) + 2R(2,3) + R(3,1) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,1) + 2R(2,3) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,1) + R(1,2) + 2R(2,3) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,1) + 2R(2,3) + R(3,2) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,1) + R(1,2) + 2R(2,3) + R(3,2) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + 2R(2,3) + R(3,1) + R(3,2) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + 2R(1,3) + R(2,1) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + 2R(1,3) + R(2,1) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + 2R(1,3) + R(2,1) + R(3,1) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + 2R(1,3) + R(2,1) + R(3,1) + R(3,2) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,1) + R(3,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(1,3) + R(2,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(2,1) + R(3,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3,

<a id="S1459"></a>
**Original · PDF p.139:** M1 + 2M2 + R(1,3) + R(2,2) + R(2,3) + R(3,1) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,1) + R(1,3) + R(2,2) + R(2,3) + R(3,3) ≥2F1 + 2F2 + 3F3,
**English:** M1 + 2M2 + R(1,3) + R(2,2) + R(2,3) + R(3,1) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,1) + R(1,3) + R(2,2) + R(2,3) + R(3,3) ≥2F1 + 2F2 + 3F3,

<a id="S1460"></a>
**Original · PDF p.139:** M1 + 2M2 + R(2,1) + R(2,2) + R(3,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,1) + R(2,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + 2R(1,3) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + 3F3,
**English:** M1 + 2M2 + R(2,1) + R(2,2) + R(3,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,1) + R(2,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + 2R(1,3) + R(2,1) + R(2,2) + R(3,1) ≥2F1 + 2F2 + 3F3,


<a id="pdf-page-140"></a>
## PDF page 140

<a id="S1461"></a>
**Original · PDF p.140:** M1 + 2M2 + 2R(1,3) + R(2,1) + R(2,2) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,1) + R(1,2) + R(2,3) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,1) + R(2,3) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,3) + R(3,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,1) + R(1,2) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3,
**English:** M1 + 2M2 + 2R(1,3) + R(2,1) + R(2,2) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,1) + R(1,2) + R(2,3) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,1) + R(2,3) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,2) + R(2,3) + R(3,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,1) + R(1,2) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3,

<a id="S1462"></a>
**Original · PDF p.140:** M1 + 2M2 + R(1,1) + R(1,3) + R(2,3) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,3) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3,
**English:** M1 + 2M2 + R(1,1) + R(1,3) + R(2,3) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3, M1 + 2M2 + R(1,3) + R(2,3) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3,

<a id="S1463"></a>
**Original · PDF p.140:** M1 + 2M2 + R(1,2) + R(3,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,3) + R(2,1) + R(2,3) + 2R(3,3) ≥2F1 + 2F2 + 3F3,
**English:** M1 + 2M2 + R(1,2) + R(3,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,3) + R(2,1) + R(2,3) + 2R(3,3) ≥2F1 + 2F2 + 3F3,

<a id="S1464"></a>
**Original · PDF p.140:** 2M1 + M2 + R(1,3) + R(2,3) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,1) + R(2,3) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3,
**English:** 2M1 + M2 + R(1,3) + R(2,3) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,1) + R(2,3) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3,

<a id="S1465"></a>
**Original · PDF p.140:** 2M1 + M2 + R(1,1) + R(2,1) + R(2,3) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,3) + R(2,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,1) + R(2,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + R(2,3) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,1) + R(3,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,3) + R(3,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + R(2,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,1) + R(2,3) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + R(2,3) + 2R(3,1) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + R(2,1) + 2R(3,1) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,3) + 2R(3,1) + R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,1) + 2R(3,1) + R(3,3) ≥2F1 + 2F2 + 3F3,
**English:** 2M1 + M2 + R(1,1) + R(2,1) + R(2,3) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,3) + R(2,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,1) + R(2,1) + R(3,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + R(2,3) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,1) + R(3,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,3) + R(3,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + R(2,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,1) + R(2,3) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + R(2,3) + 2R(3,1) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + R(2,1) + 2R(3,1) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,3) + 2R(3,1) + R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,1) + 2R(3,1) + R(3,3) ≥2F1 + 2F2 + 3F3,

<a id="S1466"></a>
**Original · PDF p.140:** 2M1 + M2 + R(1,3) + R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,1) + R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3,
**English:** 2M1 + M2 + R(1,3) + R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,1) + R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3,

<a id="S1467"></a>
**Original · PDF p.140:** 2M1 + M2 + R(1,2) + R(2,2) + 2R(3,1) + R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + R(2,2) + 2R(3,1) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,2) + R(3,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + R(2,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,3) + R(2,1) + R(2,3) + 2R(3,2) ≥2F1 + 2F2 + 3F3,
**English:** 2M1 + M2 + R(1,2) + R(2,2) + 2R(3,1) + R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + R(2,2) + 2R(3,1) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,2) + R(3,1) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(1,3) + R(2,2) + 2R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,3) + R(2,1) + R(2,3) + 2R(3,2) ≥2F1 + 2F2 + 3F3,


<a id="pdf-page-141"></a>
## PDF page 141

<a id="S1468"></a>
**Original · PDF p.141:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1469"></a>
**Original · PDF p.141:** 2M1 + M2 + R(1,1) + R(2,1) + R(2,3) + 2R(3,2) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,1) + R(2,3) + 2R(3,2) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,1) + R(2,1) + 2R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,3) + R(2,1) + 2R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,1) + 2R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3
**English:** 2M1 + M2 + R(1,1) + R(2,1) + R(2,3) + 2R(3,2) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,1) + R(2,3) + 2R(3,2) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,1) + R(2,1) + 2R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,3) + R(2,1) + 2R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3, 2M1 + M2 + R(1,2) + R(2,1) + 2R(3,2) + R(3,3) ≥2F1 + 2F2 + 3F3

<a id="S1470"></a>
**Original · PDF p.141:** 2M1 + M2 + R(1,3) + R(2,1) + 2R(2,2) + R(3,3) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + 2R(2,1) + R(2,2) + R(3,3) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,1) + R(3,3) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,2) + R(3,3) ≥2F1 + 3F2 + 2F3,
**English:** 2M1 + M2 + R(1,3) + R(2,1) + 2R(2,2) + R(3,3) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + 2R(2,1) + R(2,2) + R(3,3) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,1) + R(3,3) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,2) + R(3,3) ≥2F1 + 3F2 + 2F3,

<a id="S1471"></a>
**Original · PDF p.141:** 2M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(2,3) + R(3,3) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(2,3) + R(3,3) ≥2F1 + 3F2 + 2F3,
**English:** 2M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(2,3) + R(3,3) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(2,3) + R(3,3) ≥2F1 + 3F2 + 2F3,

<a id="S1472"></a>
**Original · PDF p.141:** 2M1 + M2 + R(1,2) + R(2,2) + 2R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + R(2,2) + 2R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,1) + R(2,2) + 2R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + 2R(2,3) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(2,3) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + 2R(2,3) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,2) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,1) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + R(2,1) + 2R(2,2) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + 2R(2,1) + R(2,2) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,2) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + 2R(2,2) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + 2R(2,1) + R(2,2) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + R(2,1) + 2R(2,2) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,1) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + 2R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + 2R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(2,2) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + 2R(2,2) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3,
**English:** 2M1 + M2 + R(1,2) + R(2,2) + 2R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + R(2,2) + 2R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,1) + R(2,2) + 2R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + 2R(2,3) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(2,3) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + 2R(2,3) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,2) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,1) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + R(2,1) + 2R(2,2) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + 2R(2,1) + R(2,2) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,2) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + 2R(2,2) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + 2R(2,1) + R(2,2) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + R(2,1) + 2R(2,2) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(1,3) + 2R(2,1) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,3) + 2R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + 2R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(2,2) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + 2R(2,2) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3,


<a id="pdf-page-142"></a>
## PDF page 142

<a id="S1473"></a>
**Original · PDF p.142:** 2M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(2,3) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(2,3) + R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,2) + R(2,1) + R(2,2) + R(2,3) + R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,2) + R(2,2) + R(2,3) + R(3,2) ≥2F1 + 3F2 + 2F3,
**English:** 2M1 + M2 + R(1,1) + R(2,1) + R(2,2) + R(2,3) + R(3,2) ≥2F1 + 3F2 + 2F3, 2M1 + M2 + R(1,2) + R(2,1) + R(2,2) + R(2,3) + R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,2) + R(2,1) + R(2,2) + R(2,3) + R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,2) + R(2,2) + R(2,3) + R(3,2) ≥2F1 + 3F2 + 2F3,

<a id="S1474"></a>
**Original · PDF p.142:** M1 + 2M2 + R(1,3) + R(2,1) + 2R(2,2) + R(2,3) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + 2R(2,2) + R(2,3) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(2,1) + 2R(2,2) + R(3,1) + R(3,3) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,2) + 2R(2,2) + R(3,1) + R(3,3) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + 2R(1,2) + R(2,2) + R(3,1) + R(3,3) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + 2R(1,2) + R(2,1) + R(3,1) + R(3,3) ≥2F1 + 3F2 + 2F3,
**English:** M1 + 2M2 + R(1,3) + R(2,1) + 2R(2,2) + R(2,3) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + 2R(2,2) + R(2,3) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(2,1) + 2R(2,2) + R(3,1) + R(3,3) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,2) + 2R(2,2) + R(3,1) + R(3,3) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + 2R(1,2) + R(2,2) + R(3,1) + R(3,3) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + 2R(1,2) + R(2,1) + R(3,1) + R(3,3) ≥2F1 + 3F2 + 2F3,

<a id="S1475"></a>
**Original · PDF p.142:** M1 + 2M2 + R(1,2) + R(2,1) + R(2,2) + R(3,2) + R(3,3) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,2) + R(2,2) + R(3,2) + R(3,3) ≥2F1 + 3F2 + 2F3,
**English:** M1 + 2M2 + R(1,2) + R(2,1) + R(2,2) + R(3,2) + R(3,3) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,2) + R(2,2) + R(3,2) + R(3,3) ≥2F1 + 3F2 + 2F3,

<a id="S1476"></a>
**Original · PDF p.142:** M1 + 2M2 + R(1,3) + 2R(2,2) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,1) + 2R(2,2) + R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + 2R(2,2) + R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + 2R(1,2) + R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,2) + 2R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,2) + R(1,3) + 2R(2,2) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + 2R(1,2) + R(1,3) + R(2,2) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + 2R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + 2R(1,2) + R(2,1) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,1) + 2R(2,2) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + 2R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(2,1) + 2R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,1) + R(2,3) + 2R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + R(2,3) + 2R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,3) + R(3,1) + 2R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + R(2,2) + 2R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,1) + R(2,2) + 2R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,2) + R(3,1) + 2R(3,2) ≥2F1 + 3F2 + 2F3
**English:** M1 + 2M2 + R(1,3) + 2R(2,2) + R(3,1) + R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,1) + 2R(2,2) + R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + 2R(2,2) + R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + 2R(1,2) + R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,2) + 2R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,2) + R(1,3) + 2R(2,2) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + 2R(1,2) + R(1,3) + R(2,2) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + 2R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + 2R(1,2) + R(2,1) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,1) + 2R(2,2) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + 2R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(2,1) + 2R(2,2) + R(2,3) + R(3,1) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,1) + R(2,3) + 2R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + R(2,3) + 2R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,3) + R(3,1) + 2R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + R(2,2) + 2R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,1) + R(2,2) + 2R(3,2) ≥2F1 + 3F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,2) + R(3,1) + 2R(3,2) ≥2F1 + 3F2 + 2F3

<a id="S1477"></a>
**Original · PDF p.142:** 2M1 + M2 + 2R(1,1) + R(2,1) + R(2,3) + R(3,3) ≥3F1 + 2F2 + 2F3,
**English:** 2M1 + M2 + 2R(1,1) + R(2,1) + R(2,3) + R(3,3) ≥3F1 + 2F2 + 2F3,


<a id="pdf-page-143"></a>
## PDF page 143

<a id="S1478"></a>
**Original · PDF p.143:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1479"></a>
**Original · PDF p.143:** 2M1 + M2 + 2R(1,2) + R(2,1) + R(2,3) + R(3,3) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,2) + R(2,3) + R(3,3) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,2) + R(2,3) + R(3,3) ≥3F1 + 2F2 + 2F3,
**English:** 2M1 + M2 + 2R(1,2) + R(2,1) + R(2,3) + R(3,3) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,2) + R(2,3) + R(3,3) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,2) + R(2,3) + R(3,3) ≥3F1 + 2F2 + 2F3,

<a id="S1480"></a>
**Original · PDF p.143:** 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) + R(3,3) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,2) + R(3,3) ≥3F1 + 2F2 + 2F3,
**English:** 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) + R(3,3) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,2) + R(3,3) ≥3F1 + 2F2 + 2F3,

<a id="S1481"></a>
**Original · PDF p.143:** 2M1 + M2 + 2R(1,3) + R(2,3) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,2) + R(2,1) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,2) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,2) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,3) + R(2,2) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,3) + R(2,2) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,3) + R(2,2) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,3) + R(2,1) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,3) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,3) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(2,1) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,3) + R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,3) + R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,2) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,2) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,2) + R(2,1) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(2,1) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(2,2) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(2,1) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3,
**English:** 2M1 + M2 + 2R(1,3) + R(2,3) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,2) + R(2,1) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,2) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,2) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,3) + R(2,2) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,3) + R(2,2) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,3) + R(2,2) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,3) + R(2,1) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,3) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,3) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(2,1) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,3) + R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,3) + R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(1,2) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + 2R(1,2) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,2) + R(2,1) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(2,1) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(2,2) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + 2R(1,1) + R(2,1) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3,

<a id="S1482"></a>
**Original · PDF p.143:** 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,2) + R(3,1) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + R(2,1) + R(2,2) + R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥3F1 + 2F2 + 2F3,
**English:** 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,2) + R(3,1) ≥3F1 + 2F2 + 2F3, 2M1 + M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + R(2,1) + R(2,2) + R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) + R(3,1) ≥3F1 + 2F2 + 2F3,

<a id="S1483"></a>
**Original · PDF p.143:** M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,3) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,2) + R(2,3) ≥3F1 + 2F2 + 2F3,
**English:** M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,3) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,2) + R(2,3) ≥3F1 + 2F2 + 2F3,


<a id="pdf-page-144"></a>
## PDF page 144

<a id="S1484"></a>
**Original · PDF p.144:** M1 + 2M2 + R(1,2) + 2R(2,1) + R(3,2) + R(3,3) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(2,1) + R(3,2) + R(3,3) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + 2R(2,1) + R(3,2) + R(3,3) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,2) + R(3,2) + R(3,3) ≥3F1 + 2F2 + 2F3,
**English:** M1 + 2M2 + R(1,2) + 2R(2,1) + R(3,2) + R(3,3) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(2,1) + R(3,2) + R(3,3) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + 2R(2,1) + R(3,2) + R(3,3) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,2) + R(3,2) + R(3,3) ≥3F1 + 2F2 + 2F3,

<a id="S1485"></a>
**Original · PDF p.144:** M1 + 2M2 + R(1,1) + R(2,1) + R(2,2) + R(3,1) + R(3,3) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,2) + R(2,1) + R(3,1) + R(3,3) ≥3F1 + 2F2 + 2F3,
**English:** M1 + 2M2 + R(1,1) + R(2,1) + R(2,2) + R(3,1) + R(3,3) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,2) + R(2,1) + R(3,1) + R(3,3) ≥3F1 + 2F2 + 2F3,

<a id="S1486"></a>
**Original · PDF p.144:** M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,2) + 2R(2,1) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,3) + 2R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(2,3) + 2R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,2) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,2) + R(1,3) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + 2R(2,1) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,2) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,2) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,2) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(2,2) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(2,2) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,2) + R(1,3) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3
**English:** M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,2) + 2R(2,1) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,3) + 2R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(2,3) + 2R(3,1) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,2) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,2) + R(1,3) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + 2R(2,1) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,3) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,3) + 2R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,1) + R(3,2) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(1,2) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(1,2) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,3) + R(2,2) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,1) + R(2,2) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + 2R(1,1) + R(2,2) + R(2,3) + R(3,1) ≥3F1 + 2F2 + 2F3, M1 + 2M2 + R(1,2) + R(1,3) + R(2,3) + 2R(3,1) ≥3F1 + 2F2 + 2F3

<a id="S1487"></a>
**Original · PDF p.144:** 证明(3.71) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程进行 置换扩展，可得以下派生不等式：
**English:** After the demonstration of , after the demonstration of , the symmetability based on the symmetmms of the index and the user index of the document based on the index to the document and the symmms of the symmyms based on the symmsyms of the index of the document and the user index of the user index, the replacement extension as shown in Example 3.3.2, extends the replacement extension to the following derived variations:

<a id="S1488"></a>
**Original · PDF p.144:** 2M1 + 2M2 + R(1,2) + R(1,3) + 3R(2,2) + R(3,1) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,3) + R(2,1) + 3R(2,2) + R(3,1) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,2) + R(2,1) + R(3,1) + 3R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(1,3) + R(2,1) + 3R(3,3) ≥3F1 + 2F2 + 4F3,
**English:** 2M1 + 2M2 + R(1,2) + R(1,3) + 3R(2,2) + R(3,1) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,3) + R(2,1) + 3R(2,2) + R(3,1) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,2) + R(2,1) + R(3,1) + 3R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(1,3) + R(2,1) + 3R(3,3) ≥3F1 + 2F2 + 4F3,


<a id="pdf-page-145"></a>
## PDF page 145

<a id="S1489"></a>
**Original · PDF p.145:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1490"></a>
**Original · PDF p.145:** 2M1 + 2M2 + R(1,2) + R(2,1) + R(3,2) + 3R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(2,1) + R(2,3) + 3R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,3) + 3R(2,2) + R(2,3) + R(3,1) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,3) + 3R(2,2) + R(3,1) + R(3,2) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + 3R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 3R(1,1) + R(1,3) + R(2,3) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 3R(1,1) + R(1,2) + R(2,3) + R(3,2) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,2) ≥4F1 + 3F2 + 2F3
**English:** 2M1 + 2M2 + R(1,2) + R(2,1) + R(3,2) + 3R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(2,1) + R(2,3) + 3R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,3) + 3R(2,2) + R(2,3) + R(3,1) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,3) + 3R(2,2) + R(3,1) + R(3,2) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + 3R(1,1) + R(2,3) + R(3,1) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 3R(1,1) + R(1,3) + R(2,3) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 3R(1,1) + R(1,2) + R(2,3) + R(3,2) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,2) ≥4F1 + 3F2 + 2F3

<a id="S1491"></a>
**Original · PDF p.145:** 证明(3.72) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程进行 置换扩展，可得以下派生不等式：
**English:** After the demonstration of , after the demonstration of , the symmetability based on the symmetmms of the index and the user index of the document based on the index to the document and the symmms of the symmyms based on the symmsyms of the index of the document and the user index of the user index, the replacement extension as shown in Example 3.3.2, extends the replacement extension to the following derived variations:

<a id="S1492"></a>
**Original · PDF p.145:** 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,1) + R(3,2) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(2,1) + R(2,3) + R(3,1) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,1) + R(3,1) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,3) + R(3,1) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + R(1,2) + 2R(2,2) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,3) + R(2,1) + 2R(2,2) + R(2,3) + R(3,2) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,3) + R(2,1) + R(2,3) + R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(2,3) + R(3,1) + R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(1,3) + R(2,3) + R(3,1) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,3) + R(2,1) + R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(1,3) + R(2,1) + 2R(2,2) + R(3,2) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,2) + R(2,1) + 2R(2,2) + R(2,3) + R(3,1) ≥3F1 + 4F2 + 2F3
**English:** 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,1) + R(3,2) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(2,1) + R(2,3) + R(3,1) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,1) + R(3,1) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,3) + R(3,1) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + R(1,2) + 2R(2,2) + R(2,3) + R(3,1) + R(3,2) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,3) + R(2,1) + 2R(2,2) + R(2,3) + R(3,2) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,3) + R(2,1) + R(2,3) + R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(2,3) + R(3,1) + R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(1,3) + R(2,3) + R(3,1) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,3) + R(2,1) + R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(1,3) + R(2,1) + 2R(2,2) + R(3,2) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,2) + R(2,1) + 2R(2,2) + R(2,3) + R(3,1) ≥3F1 + 4F2 + 2F3

<a id="S1493"></a>
**Original · PDF p.145:** 证明公式(3.73) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1494"></a>
**Original · PDF p.145:** 2M1 + 2M2 + 2R(1,1) + 2R(2,1) + R(2,3) + R(3,2) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + 2R(1,2) + R(2,3) + R(3,2) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(2,3) + 2R(3,1) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + 2R(1,3) + R(2,3) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + R(1,3) + 2R(2,2) + R(3,1) + 2R(3,2) ≥2F1 + 4F2 + 3F3,
**English:** 2M1 + 2M2 + 2R(1,1) + 2R(2,1) + R(2,3) + R(3,2) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + 2R(1,2) + R(2,3) + R(3,2) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(2,3) + 2R(3,1) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + 2R(1,3) + R(2,3) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + R(1,3) + 2R(2,2) + R(3,1) + 2R(3,2) ≥2F1 + 4F2 + 3F3,


<a id="pdf-page-146"></a>
## PDF page 146

<a id="S1495"></a>
**Original · PDF p.146:** 2M1 + 2M2 + R(1,3) + 2R(2,2) + 2R(2,3) + R(3,1) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,2) + R(2,1) + 2R(2,3) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(2,1) + 2R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + 2R(1,3) + R(2,1) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(2,1) + 2R(3,1) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + 2R(1,2) + R(1,3) + 2R(2,2) + R(3,1) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,3) + 2R(2,1) + 2R(2,2) + R(3,1) ≥3F1 + 4F2 + 2F3
**English:** 2M1 + 2M2 + R(1,3) + 2R(2,2) + 2R(2,3) + R(3,1) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,2) + R(2,1) + 2R(2,3) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(2,1) + 2R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + 2R(1,3) + R(2,1) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(2,1) + 2R(3,1) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + 2R(1,2) + R(1,3) + 2R(2,2) + R(3,1) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,3) + 2R(2,1) + 2R(2,2) + R(3,1) ≥3F1 + 4F2 + 2F3

<a id="S1496"></a>
**Original · PDF p.146:** 证明公式(3.74) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1497"></a>
**Original · PDF p.146:** 2M1 + 2M2 + 2R(1,1) + 2R(2,1) + R(3,1) + R(3,2) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + 2R(1,2) + R(1,3) + R(2,3) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,3) + 2R(3,1) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + 2R(1,3) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + R(1,2) + R(1,3) + 2R(2,2) + 2R(3,2) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(2,1) + 2R(2,2) + 2R(2,3) + R(3,1) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,2) + R(1,3) + 2R(2,3) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(2,1) + R(3,1) + 2R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + 2R(1,3) + R(2,1) + R(2,3) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,2) + 2R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + 2R(1,2) + 2R(2,2) + R(3,1) + R(3,2) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,3) + 2R(2,1) + 2R(2,2) + R(2,3) ≥3F1 + 4F2 + 2F3
**English:** 2M1 + 2M2 + 2R(1,1) + 2R(2,1) + R(3,1) + R(3,2) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + 2R(1,2) + R(1,3) + R(2,3) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,3) + 2R(3,1) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + 2R(1,3) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + R(1,2) + R(1,3) + 2R(2,2) + 2R(3,2) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(2,1) + 2R(2,2) + 2R(2,3) + R(3,1) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,2) + R(1,3) + 2R(2,3) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(2,1) + R(3,1) + 2R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + 2R(1,3) + R(2,1) + R(2,3) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,2) + 2R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + 2R(1,2) + 2R(2,2) + R(3,1) + R(3,2) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,3) + 2R(2,1) + 2R(2,2) + R(2,3) ≥3F1 + 4F2 + 2F3

<a id="S1498"></a>
**Original · PDF p.146:** 证明公式(3.75) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1499"></a>
**Original · PDF p.146:** 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,2) + R(2,3) + R(3,1) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,2) + R(3,2) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(3,1) + R(3,2) + R(3,3) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,3) + R(3,3) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + R(1,2) + 2R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,3) + R(2,1) + 2R(2,2) + R(2,3) + R(3,3) ≥2F1 + 4F2 + 3F3,
**English:** 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,2) + R(2,3) + R(3,1) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,2) + R(3,2) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(3,1) + R(3,2) + R(3,3) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,3) + R(3,3) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + R(1,2) + 2R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,3) + R(2,1) + 2R(2,2) + R(2,3) + R(3,3) ≥2F1 + 4F2 + 3F3,


<a id="pdf-page-147"></a>
## PDF page 147

<a id="S1500"></a>
**Original · PDF p.147:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1501"></a>
**Original · PDF p.147:** 2M1 + 2M2 + R(1,3) + R(2,1) + R(2,2) + R(2,3) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(2,2) + R(3,1) + R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,1) + R(1,2) + R(1,3) + R(2,3) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,1) + R(2,1) + R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,1) + R(1,2) + R(1,3) + 2R(2,2) + R(3,2) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,1) + R(2,1) + 2R(2,2) + R(2,3) + R(3,1) ≥3F1 + 4F2 + 2F3
**English:** 2M1 + 2M2 + R(1,3) + R(2,1) + R(2,2) + R(2,3) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(2,2) + R(3,1) + R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,1) + R(1,2) + R(1,3) + R(2,3) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,1) + R(2,1) + R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,1) + R(1,2) + R(1,3) + 2R(2,2) + R(3,2) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,1) + R(2,1) + 2R(2,2) + R(2,3) + R(3,1) ≥3F1 + 4F2 + 2F3

<a id="S1502"></a>
**Original · PDF p.147:** 证明公式(3.76) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1503"></a>
**Original · PDF p.147:** 2M1 + 2M2 + R(1,1) + R(1,3) + R(2,1) + 2R(2,2) + R(2,3) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,1) + R(1,2) + 2R(2,2) + R(3,1) + R(3,2) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,1) + R(1,3) + R(2,1) + R(2,3) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,1) + R(1,2) + R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(2,1) + R(2,2) + R(3,1) + R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(1,3) + R(2,2) + R(2,3) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(2,1) + 2R(2,2) + R(2,3) + R(3,1) + R(3,3) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,2) + R(1,3) + 2R(2,2) + R(3,2) + R(3,3) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,3) + R(3,1) + R(3,3) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(3,2) + R(3,3) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,2) + R(2,3) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,2) + R(3,1) + R(3,2) ≥4F1 + 3F2 + 2F3
**English:** 2M1 + 2M2 + R(1,1) + R(1,3) + R(2,1) + 2R(2,2) + R(2,3) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,1) + R(1,2) + 2R(2,2) + R(3,1) + R(3,2) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,1) + R(1,3) + R(2,1) + R(2,3) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,1) + R(1,2) + R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(2,1) + R(2,2) + R(3,1) + R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(1,3) + R(2,2) + R(2,3) + 2R(3,3) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(2,1) + 2R(2,2) + R(2,3) + R(3,1) + R(3,3) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + R(1,2) + R(1,3) + 2R(2,2) + R(3,2) + R(3,3) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,3) + R(3,1) + R(3,3) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(3,2) + R(3,3) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,2) + R(2,3) ≥4F1 + 3F2 + 2F3, 2M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,2) + R(3,1) + R(3,2) ≥4F1 + 3F2 + 2F3

<a id="S1504"></a>
**Original · PDF p.147:** 证明公式(3.77) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1505"></a>
**Original · PDF p.147:** 2M1 + 2M2 + 2R(1,2) + R(1,3) + 2R(2,1) + R(3,1) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,2) + 2R(1,3) + R(2,1) + 2R(3,1) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(2,1) + 2R(2,3) + 2R(3,2) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,3) + 2R(2,3) + R(3,1) + 2R(3,2) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + 2R(1,3) + R(2,3) + 2R(3,1) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,2) + 2R(2,1) + R(2,3) + R(3,2) ≥4F1 + 3F2 + 2F3
**English:** 2M1 + 2M2 + 2R(1,2) + R(1,3) + 2R(2,1) + R(3,1) ≥3F1 + 4F2 + 2F3, 2M1 + 2M2 + R(1,2) + 2R(1,3) + R(2,1) + 2R(3,1) ≥3F1 + 2F2 + 4F3, 2M1 + 2M2 + R(1,2) + R(2,1) + 2R(2,3) + 2R(3,2) ≥2F1 + 3F2 + 4F3, 2M1 + 2M2 + R(1,3) + 2R(2,3) + R(3,1) + 2R(3,2) ≥2F1 + 4F2 + 3F3, 2M1 + 2M2 + 2R(1,3) + R(2,3) + 2R(3,1) + R(3,2) ≥4F1 + 2F2 + 3F3, 2M1 + 2M2 + 2R(1,2) + 2R(2,1) + R(2,3) + R(3,2) ≥4F1 + 3F2 + 2F3


<a id="pdf-page-148"></a>
## PDF page 148

<a id="S1506"></a>
**Original · PDF p.148:** 证明公式(3.78) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1507"></a>
**Original · PDF p.148:** 3M1 + 2M2 + R(1,1) + 2R(1,2) + R(2,3) + R(3,1) + 2R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,1) + 2R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + 2R(1,1) + R(1,2) + 2R(2,3) + R(3,1) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + R(1,1) + R(1,3) + 2R(2,1) + R(3,2) + 2R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + 2R(1,1) + R(1,2) + R(2,2) + 2R(2,3) + R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,1) + 2R(1,3) + R(2,1) + 2R(2,2) + R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + R(1,3) + R(2,1) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,1) + R(1,2) + 2R(2,2) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + R(2,2) + R(3,2) + 2R(3,3) ≥3F1 + 4F2 + 4F3, 3M1 + 2M2 + R(1,2) + 2R(2,2) + R(2,3) + 2R(3,1) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + 2R(2,2) + R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,2) + R(2,2) + R(2,3) + R(3,1) + 2R(3,3) ≥3F1 + 4F2 + 4F3
**English:** 3M1 + 2M2 + R(1,1) + 2R(1,2) + R(2,3) + R(3,1) + 2R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,1) + 2R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + 2R(1,1) + R(1,2) + 2R(2,3) + R(3,1) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + R(1,1) + R(1,3) + 2R(2,1) + R(3,2) + 2R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + 2R(1,1) + R(1,2) + R(2,2) + 2R(2,3) + R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,1) + 2R(1,3) + R(2,1) + 2R(2,2) + R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + R(1,3) + R(2,1) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,1) + R(1,2) + 2R(2,2) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + R(2,2) + R(3,2) + 2R(3,3) ≥3F1 + 4F2 + 4F3, 3M1 + 2M2 + R(1,2) + 2R(2,2) + R(2,3) + 2R(3,1) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + 2R(2,2) + R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,2) + R(2,2) + R(2,3) + R(3,1) + 2R(3,3) ≥3F1 + 4F2 + 4F3

<a id="S1508"></a>
**Original · PDF p.148:** 证明公式(3.79) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1509"></a>
**Original · PDF p.148:** 3M1 + 2M2 + R(1,1) + 2R(1,2) + R(2,3) + 2R(3,1) + R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + R(1,1) + 2R(1,3) + R(2,1) + 2R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + R(1,1) + R(1,2) + 2R(2,3) + 2R(3,1) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + R(1,1) + 2R(1,3) + 2R(2,1) + R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + R(1,1) + 2R(1,2) + R(2,2) + 2R(2,3) + R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,1) + 2R(1,3) + 2R(2,1) + R(2,2) + R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,1) + 2R(1,2) + R(2,2) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3, 3M1 + 2M2 + R(1,2) + R(2,2) + 2R(2,3) + 2R(3,1) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + R(2,2) + 2R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,2) + R(2,2) + 2R(2,3) + R(3,1) + R(3,3) ≥3F1 + 4F2 + 4F3
**English:** 3M1 + 2M2 + R(1,1) + 2R(1,2) + R(2,3) + 2R(3,1) + R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + R(1,1) + 2R(1,3) + R(2,1) + 2R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + R(1,1) + R(1,2) + 2R(2,3) + 2R(3,1) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + R(1,1) + 2R(1,3) + 2R(2,1) + R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + R(1,1) + 2R(1,2) + R(2,2) + 2R(2,3) + R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,1) + 2R(1,3) + 2R(2,1) + R(2,2) + R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,1) + 2R(1,2) + R(2,2) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3, 3M1 + 2M2 + R(1,2) + R(2,2) + 2R(2,3) + 2R(3,1) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + R(2,2) + 2R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,2) + R(2,2) + 2R(2,3) + R(3,1) + R(3,3) ≥3F1 + 4F2 + 4F3

<a id="S1510"></a>
**Original · PDF p.148:** 证明公式(3.80) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.


<a id="pdf-page-149"></a>
## PDF page 149

<a id="S1511"></a>
**Original · PDF p.149:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1512"></a>
**Original · PDF p.149:** 3M1 + 2M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) + R(3,2) + 2R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + 2R(1,1) + R(1,2) + R(2,3) + R(3,1) + R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + R(1,1) + R(1,2) + R(2,1) + R(2,3) + R(3,1) + 2R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + 2R(1,1) + R(1,3) + R(2,1) + R(2,3) + R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + R(1,1) + R(1,2) + R(1,3) + 2R(2,2) + R(2,3) + R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,1) + R(2,2) + R(2,3) + R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,1) + R(1,3) + R(2,1) + 2R(2,2) + R(3,1) + R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + R(1,2) + R(2,2) + R(2,3) + R(3,1) + R(3,2) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,2) + R(2,1) + R(2,2) + R(2,3) + R(3,1) + 2R(3,3) ≥3F1 + 4F2 + 4F3, 3M1 + 2M2 + R(1,3) + R(2,1) + 2R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + R(1,2) + R(1,3) + R(2,1) + R(2,2) + R(3,2) + 2R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,2) + R(2,3) + R(3,1) + R(3,3) ≥3F1 + 4F2 + 4F3 证明公式(3.81) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** 3M1 + 2M2 + R(1,1) + R(1,2) + R(1,3) + R(2,1) + R(3,2) + 2R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + 2R(1,1) + R(1,2) + R(2,3) + R(3,1) + R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + R(1,1) + R(1,2) + R(2,1) + R(2,3) + R(3,1) + 2R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + 2R(1,1) + R(1,3) + R(2,1) + R(2,3) + R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + R(1,1) + R(1,2) + R(1,3) + 2R(2,2) + R(2,3) + R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + 2R(1,1) + R(1,3) + R(2,1) + R(2,2) + R(2,3) + R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,1) + R(1,3) + R(2,1) + 2R(2,2) + R(3,1) + R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + R(1,2) + R(2,2) + R(2,3) + R(3,1) + R(3,2) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,2) + R(2,1) + R(2,2) + R(2,3) + R(3,1) + 2R(3,3) ≥3F1 + 4F2 + 4F3, 3M1 + 2M2 + R(1,3) + R(2,1) + 2R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + R(1,2) + R(1,3) + R(2,1) + R(2,2) + R(3,2) + 2R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,2) + R(2,3) + R(3,1) + R(3,3) ≥3F1 + 4F2 + 4F3 证明公式(3.81) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：

<a id="S1513"></a>
**Original · PDF p.149:** 2M1 + 3M2 + R(1,1) + R(2,1) + 2R(2,2) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,1) + R(1,2) + 2R(1,3) + 2R(2,2) + R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,2) + 2R(2,3) + R(3,1) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,1) + 2R(2,1) + R(3,1) + R(3,2) + 2R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + 2R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + 2R(1,1) + R(1,2) + R(1,3) + 2R(2,3) + R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + 2R(1,1) + R(2,1) + R(3,1) + 2R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + 2R(1,2) + R(2,2) + R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 4F2 + 4F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + R(2,2) + R(2,3) + 2R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + 2R(2,2) + R(2,3) + R(3,3) ≥3F1 + 4F2 + 4F3, 3M1 + 2M2 + R(1,2) + 2R(2,2) + 2R(3,1) + R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3
**English:** 2M1 + 3M2 + R(1,1) + R(2,1) + 2R(2,2) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,1) + R(1,2) + 2R(1,3) + 2R(2,2) + R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + R(1,2) + R(1,3) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + 2R(1,1) + R(2,1) + R(2,2) + 2R(2,3) + R(3,1) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,1) + 2R(2,1) + R(3,1) + R(3,2) + 2R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + 2R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + 2R(1,1) + R(1,2) + R(1,3) + 2R(2,3) + R(3,3) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + 2R(1,1) + R(2,1) + R(3,1) + 2R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + 2R(1,2) + R(2,2) + R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 4F2 + 4F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + R(2,2) + R(2,3) + 2R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + 2R(2,2) + R(2,3) + R(3,3) ≥3F1 + 4F2 + 4F3, 3M1 + 2M2 + R(1,2) + 2R(2,2) + 2R(3,1) + R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3

<a id="S1514"></a>
**Original · PDF p.149:** 证明公式(3.82)，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程进行 置换扩展，可得以下派生不等式：
**English:** Pro to the formula , the symmetability based on the symmetability of the index of the document and the user index of the user index, based on the symmetability of the symmet by the symmet and , as the process indicated in Example 3.3.2, is used to replace extension, which can be extended by the following derived variations:

<a id="S1515"></a>
**Original · PDF p.149:** 3M1 + 2M2 + R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + 2R(3,1) ≥4F1 + 3F2 + 4F3,
**English:** 3M1 + 2M2 + R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + 2R(3,1) ≥4F1 + 3F2 + 4F3,


<a id="pdf-page-150"></a>
## PDF page 150

<a id="S1516"></a>
**Original · PDF p.150:** 3M1 + 2M2 + 2R(1,3) + R(2,1) + R(3,1) + 2R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,3) + 2R(3,1) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + R(1,1) + 2R(1,3) + 2R(2,1) + R(3,1) + R(3,2) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + 2R(1,2) + R(2,1) + R(2,2) + 2R(2,3) + R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,1) + R(1,2) + 2R(1,3) + 2R(2,1) + R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,1) + 2R(1,2) + R(2,1) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + R(2,2) + R(2,3) + 2R(3,2) ≥3F1 + 4F2 + 4F3, 3M1 + 2M2 + R(1,2) + 2R(2,3) + 2R(3,1) + R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + R(2,3) + 2R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,2) + R(2,2) + 2R(2,3) + R(3,1) + R(3,2) ≥3F1 + 4F2 + 4F3
**English:** 3M1 + 2M2 + 2R(1,3) + R(2,1) + R(3,1) + 2R(3,2) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,3) + 2R(3,1) + R(3,3) ≥4F1 + 3F2 + 4F3, 2M1 + 3M2 + R(1,1) + 2R(1,3) + 2R(2,1) + R(3,1) + R(3,2) ≥4F1 + 3F2 + 4F3, 3M1 + 2M2 + 2R(1,2) + R(2,1) + R(2,2) + 2R(2,3) + R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,1) + R(1,2) + 2R(1,3) + 2R(2,1) + R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,1) + R(2,2) + 2R(3,2) ≥4F1 + 4F2 + 3F3, 2M1 + 3M2 + R(1,1) + 2R(1,2) + R(2,1) + R(2,3) + 2R(3,1) ≥4F1 + 4F2 + 3F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + R(2,2) + R(2,3) + 2R(3,2) ≥3F1 + 4F2 + 4F3, 3M1 + 2M2 + R(1,2) + 2R(2,3) + 2R(3,1) + R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + R(2,3) + 2R(3,2) + R(3,3) ≥3F1 + 4F2 + 4F3, 2M1 + 3M2 + 2R(1,2) + R(2,2) + 2R(2,3) + R(3,1) + R(3,2) ≥3F1 + 4F2 + 4F3

<a id="S1517"></a>
**Original · PDF p.150:** 证明公式(3.83) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1518"></a>
**Original · PDF p.150:** 2M1 + 3M2 + 2R(1,2) + 2R(2,2) + R(3,1) + R(3,2) ≥3F1 + 5F2 + 2F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + 2R(2,2) + R(2,3) ≥3F1 + 5F2 + 2F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,2) + 2R(3,2) ≥2F1 + 5F2 + 3F3, 3M1 + 2M2 + R(2,1) + 2R(2,2) + 2R(2,3) + R(3,1) ≥2F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,3) + 2R(3,3) ≥2F1 + 3F2 + 5F3, 3M1 + 2M2 + R(2,1) + R(3,1) + 2R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + 2R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 2F2 + 5F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + R(2,3) + 2R(3,3) ≥3F1 + 2F2 + 5F3, 3M1 + 2M2 + 2R(1,1) + R(1,2) + 2R(1,3) + R(3,2) ≥5F1 + 2F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + R(2,1) + R(2,3) + 2R(3,1) ≥5F1 + 2F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + 2R(2,1) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 2F3, 3M1 + 2M2 + 2R(1,1) + 2R(1,2) + R(1,3) + R(2,3) ≥5F1 + 3F2 + 2F3
**English:** 2M1 + 3M2 + 2R(1,2) + 2R(2,2) + R(3,1) + R(3,2) ≥3F1 + 5F2 + 2F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + 2R(2,2) + R(2,3) ≥3F1 + 5F2 + 2F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,2) + 2R(3,2) ≥2F1 + 5F2 + 3F3, 3M1 + 2M2 + R(2,1) + 2R(2,2) + 2R(2,3) + R(3,1) ≥2F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,3) + 2R(3,3) ≥2F1 + 3F2 + 5F3, 3M1 + 2M2 + R(2,1) + R(3,1) + 2R(3,2) + 2R(3,3) ≥2F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + 2R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 2F2 + 5F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + R(2,3) + 2R(3,3) ≥3F1 + 2F2 + 5F3, 3M1 + 2M2 + 2R(1,1) + R(1,2) + 2R(1,3) + R(3,2) ≥5F1 + 2F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + R(2,1) + R(2,3) + 2R(3,1) ≥5F1 + 2F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + 2R(2,1) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 2F3, 3M1 + 2M2 + 2R(1,1) + 2R(1,2) + R(1,3) + R(2,3) ≥5F1 + 3F2 + 2F3

<a id="S1519"></a>
**Original · PDF p.150:** 证明公式(3.84) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1520"></a>
**Original · PDF p.150:** 2M1 + 3M2 + 3R(1,1) + R(1,2) + R(1,3) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3,
**English:** 2M1 + 3M2 + 3R(1,1) + R(1,2) + R(1,3) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3,


<a id="pdf-page-151"></a>
## PDF page 151

<a id="S1521"></a>
**Original · PDF p.151:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1522"></a>
**Original · PDF p.151:** 2M1 + 3M2 + R(1,3) + R(2,1) + 3R(2,2) + R(2,3) + R(3,1) ≥3F1 + 5F2 + 3F3, 3M1 + 2M2 + R(1,2) + R(1,3) + 3R(2,2) + R(3,1) + R(3,2) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(2,1) + R(3,1) + R(3,2) + 3R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + R(1,3) + R(2,1) + R(2,3) + 3R(3,3) ≥3F1 + 3F2 + 5F3
**English:** 2M1 + 3M2 + R(1,3) + R(2,1) + 3R(2,2) + R(2,3) + R(3,1) ≥3F1 + 5F2 + 3F3, 3M1 + 2M2 + R(1,2) + R(1,3) + 3R(2,2) + R(3,1) + R(3,2) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(2,1) + R(3,1) + R(3,2) + 3R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + R(1,3) + R(2,1) + R(2,3) + 3R(3,3) ≥3F1 + 3F2 + 5F3

<a id="S1523"></a>
**Original · PDF p.151:** 证明公式(3.85) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1524"></a>
**Original · PDF p.151:** 2M1 + 3M2 + 3R(1,1) + R(1,3) + R(2,1) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + 3R(1,1) + R(1,2) + R(2,3) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + 3R(1,1) + R(1,2) + R(2,3) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + 3R(1,1) + R(1,3) + R(2,1) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 3R(2,2) + R(2,3) + R(3,1) ≥3F1 + 5F2 + 3F3, 3M1 + 2M2 + R(1,3) + R(2,1) + 3R(2,2) + R(3,1) + R(3,2) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,3) + R(2,1) + 3R(2,2) + R(3,1) + R(3,2) ≥3F1 + 5F2 + 3F3, 3M1 + 2M2 + R(1,2) + R(1,3) + 3R(2,2) + R(2,3) + R(3,1) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + R(2,1) + R(3,2) + 3R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + R(2,1) + R(2,3) + R(3,1) + 3R(3,3) ≥3F1 + 3F2 + 5F3, 2M1 + 3M2 + R(1,2) + R(2,1) + R(2,3) + R(3,1) + 3R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + R(1,3) + R(2,1) + R(3,2) + 3R(3,3) ≥3F1 + 3F2 + 5F3
**English:** 2M1 + 3M2 + 3R(1,1) + R(1,3) + R(2,1) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + 3R(1,1) + R(1,2) + R(2,3) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + 3R(1,1) + R(1,2) + R(2,3) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + 3R(1,1) + R(1,3) + R(2,1) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 3R(2,2) + R(2,3) + R(3,1) ≥3F1 + 5F2 + 3F3, 3M1 + 2M2 + R(1,3) + R(2,1) + 3R(2,2) + R(3,1) + R(3,2) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,3) + R(2,1) + 3R(2,2) + R(3,1) + R(3,2) ≥3F1 + 5F2 + 3F3, 3M1 + 2M2 + R(1,2) + R(1,3) + 3R(2,2) + R(2,3) + R(3,1) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + R(2,1) + R(3,2) + 3R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + R(2,1) + R(2,3) + R(3,1) + 3R(3,3) ≥3F1 + 3F2 + 5F3, 2M1 + 3M2 + R(1,2) + R(2,1) + R(2,3) + R(3,1) + 3R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + R(1,3) + R(2,1) + R(3,2) + 3R(3,3) ≥3F1 + 3F2 + 5F3

<a id="S1525"></a>
**Original · PDF p.151:** 证明公式(3.86) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1526"></a>
**Original · PDF p.151:** 3M1 + 2M2 + 3R(1,1) + R(1,2) + R(1,3) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + R(1,3) + R(2,1) + 3R(2,2) + R(2,3) + R(3,1) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 3R(2,2) + R(3,1) + R(3,2) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + R(2,1) + R(2,3) + 3R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + R(2,1) + R(3,1) + R(3,2) + 3R(3,3) ≥3F1 + 3F2 + 5F3
**English:** 3M1 + 2M2 + 3R(1,1) + R(1,2) + R(1,3) + R(2,3) + R(3,2) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + 3R(1,1) + R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + R(1,3) + R(2,1) + 3R(2,2) + R(2,3) + R(3,1) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 3R(2,2) + R(3,1) + R(3,2) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + R(2,1) + R(2,3) + 3R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + R(2,1) + R(3,1) + R(3,2) + 3R(3,3) ≥3F1 + 3F2 + 5F3

<a id="S1527"></a>
**Original · PDF p.151:** 证明公式(3.87) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1528"></a>
**Original · PDF p.151:** 3M1 + 2M2 + 2R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + R(3,1) ≥5F1 + 3F2 + 3F3,
**English:** 3M1 + 2M2 + 2R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + R(3,1) ≥5F1 + 3F2 + 3F3,


<a id="pdf-page-152"></a>
## PDF page 152

<a id="S1529"></a>
**Original · PDF p.152:** 3M1 + 2M2 + 2R(1,1) + R(1,2) + 2R(1,3) + R(2,1) + R(3,2) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + R(1,2) + R(2,1) + R(2,3) + 2R(3,1) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + 2R(2,2) + R(2,3) + R(3,2) ≥3F1 + 5F2 + 3F3, 3M1 + 2M2 + R(1,2) + R(2,1) + 2R(2,2) + 2R(2,3) + R(3,1) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + R(2,1) + 2R(2,2) + 2R(3,2) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + 2R(1,2) + 2R(2,2) + R(2,3) + R(3,1) + R(3,2) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + R(2,3) + R(3,2) + 2R(3,3) ≥3F1 + 3F2 + 5F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,3) + R(3,1) + 2R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,3) + R(2,1) + R(3,1) + 2R(3,2) + 2R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + R(2,3) + 2R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 3F2 + 5F3
**English:** 3M1 + 2M2 + 2R(1,1) + R(1,2) + 2R(1,3) + R(2,1) + R(3,2) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + R(1,2) + R(2,1) + R(2,3) + 2R(3,1) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(3,1) + R(3,2) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + 2R(2,2) + R(2,3) + R(3,2) ≥3F1 + 5F2 + 3F3, 3M1 + 2M2 + R(1,2) + R(2,1) + 2R(2,2) + 2R(2,3) + R(3,1) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,2) + R(1,3) + R(2,1) + 2R(2,2) + 2R(3,2) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + 2R(1,2) + 2R(2,2) + R(2,3) + R(3,1) + R(3,2) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + R(2,3) + R(3,2) + 2R(3,3) ≥3F1 + 3F2 + 5F3, 2M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,3) + R(3,1) + 2R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,3) + R(2,1) + R(3,1) + 2R(3,2) + 2R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + R(2,3) + 2R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 3F2 + 5F3

<a id="S1530"></a>
**Original · PDF p.152:** 证明公式(3.88) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1531"></a>
**Original · PDF p.152:** 2M1 + 3M2 + 2R(1,1) + R(2,1) + R(2,2) + R(2,3) + 2R(3,1) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + 2R(1,1) + R(1,2) + 2R(1,3) + R(2,2) + R(3,2) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + 2R(2,1) + R(3,1) + R(3,2) + R(3,3) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + 2R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + R(3,3) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + R(1,1) + R(1,2) + R(1,3) + 2R(2,2) + 2R(3,2) ≥3F1 + 5F2 + 3F3, 3M1 + 2M2 + R(1,1) + R(2,1) + 2R(2,2) + 2R(2,3) + R(3,1) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + 2R(1,2) + 2R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥3F1 + 5F2 + 3F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + 2R(2,2) + R(2,3) + R(3,3) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,1) + R(1,2) + R(1,3) + 2R(2,3) + 2R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,1) + R(2,1) + R(3,1) + 2R(3,2) + 2R(3,3) ≥3F1 + 3F2 + 5F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + R(2,2) + R(2,3) + 2R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + R(2,2) + 2R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 3F2 + 5F3
**English:** 2M1 + 3M2 + 2R(1,1) + R(2,1) + R(2,2) + R(2,3) + 2R(3,1) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + 2R(1,1) + R(1,2) + 2R(1,3) + R(2,2) + R(3,2) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + 2R(1,1) + 2R(2,1) + R(3,1) + R(3,2) + R(3,3) ≥5F1 + 3F2 + 3F3, 3M1 + 2M2 + 2R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + R(3,3) ≥5F1 + 3F2 + 3F3, 2M1 + 3M2 + R(1,1) + R(1,2) + R(1,3) + 2R(2,2) + 2R(3,2) ≥3F1 + 5F2 + 3F3, 3M1 + 2M2 + R(1,1) + R(2,1) + 2R(2,2) + 2R(2,3) + R(3,1) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + 2R(1,2) + 2R(2,2) + R(3,1) + R(3,2) + R(3,3) ≥3F1 + 5F2 + 3F3, 3M1 + 2M2 + R(1,3) + 2R(2,1) + 2R(2,2) + R(2,3) + R(3,3) ≥3F1 + 5F2 + 3F3, 2M1 + 3M2 + R(1,1) + R(1,2) + R(1,3) + 2R(2,3) + 2R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,1) + R(2,1) + R(3,1) + 2R(3,2) + 2R(3,3) ≥3F1 + 3F2 + 5F3, 2M1 + 3M2 + 2R(1,3) + R(2,1) + R(2,2) + R(2,3) + 2R(3,3) ≥3F1 + 3F2 + 5F3, 3M1 + 2M2 + R(1,2) + R(2,2) + 2R(3,1) + R(3,2) + 2R(3,3) ≥3F1 + 3F2 + 5F3

<a id="S1532"></a>
**Original · PDF p.152:** 证明公式(3.89) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1533"></a>
**Original · PDF p.152:** 3M1 + 3M2 + R(1,2) + R(1,3) + R(2,1) + 2R(2,3) + 3R(3,3) ≥3F1 + 4F2 + 6F3, 3M1 + 3M2 + R(1,2) + R(2,1) + R(3,1) + 2R(3,2) + 3R(3,3) ≥3F1 + 4F2 + 6F3,
**English:** 3M1 + 3M2 + R(1,2) + R(1,3) + R(2,1) + 2R(2,3) + 3R(3,3) ≥3F1 + 4F2 + 6F3, 3M1 + 3M2 + R(1,2) + R(2,1) + R(3,1) + 2R(3,2) + 3R(3,3) ≥3F1 + 4F2 + 6F3,


<a id="pdf-page-153"></a>
## PDF page 153

<a id="S1534"></a>
**Original · PDF p.153:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1535"></a>
**Original · PDF p.153:** 3M1 + 3M2 + R(1,2) + R(1,3) + 3R(2,2) + R(3,1) + 2R(3,2) ≥3F1 + 6F2 + 4F3, 3M1 + 3M2 + R(1,3) + R(2,1) + 3R(2,2) + 2R(2,3) + R(3,1) ≥3F1 + 6F2 + 4F3, 3M1 + 3M2 + R(1,2) + R(2,1) + 2R(3,1) + R(3,2) + 3R(3,3) ≥4F1 + 3F2 + 6F3, 3M1 + 3M2 + R(1,2) + 2R(1,3) + R(2,1) + R(2,3) + 3R(3,3) ≥4F1 + 3F2 + 6F3, 3M1 + 3M2 + 3R(1,1) + R(2,1) + R(2,3) + 2R(3,1) + R(3,2) ≥6F1 + 3F2 + 4F3, 3M1 + 3M2 + 3R(1,1) + R(1,2) + 2R(1,3) + R(2,3) + R(3,2) ≥6F1 + 3F2 + 4F3, 3M1 + 3M2 + 3R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + R(3,2) ≥6F1 + 4F2 + 3F3, 3M1 + 3M2 + 3R(1,1) + 2R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥6F1 + 4F2 + 3F3, 3M1 + 3M2 + R(1,3) + 2R(2,1) + 3R(2,2) + R(2,3) + R(3,1) ≥4F1 + 6F2 + 3F3, 3M1 + 3M2 + 2R(1,2) + R(1,3) + 3R(2,2) + R(3,1) + R(3,2) ≥4F1 + 6F2 + 3F3
**English:** 3M1 + 3M2 + R(1,2) + R(1,3) + 3R(2,2) + R(3,1) + 2R(3,2) ≥3F1 + 6F2 + 4F3, 3M1 + 3M2 + R(1,3) + R(2,1) + 3R(2,2) + 2R(2,3) + R(3,1) ≥3F1 + 6F2 + 4F3, 3M1 + 3M2 + R(1,2) + R(2,1) + 2R(3,1) + R(3,2) + 3R(3,3) ≥4F1 + 3F2 + 6F3, 3M1 + 3M2 + R(1,2) + 2R(1,3) + R(2,1) + R(2,3) + 3R(3,3) ≥4F1 + 3F2 + 6F3, 3M1 + 3M2 + 3R(1,1) + R(2,1) + R(2,3) + 2R(3,1) + R(3,2) ≥6F1 + 3F2 + 4F3, 3M1 + 3M2 + 3R(1,1) + R(1,2) + 2R(1,3) + R(2,3) + R(3,2) ≥6F1 + 3F2 + 4F3, 3M1 + 3M2 + 3R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + R(3,2) ≥6F1 + 4F2 + 3F3, 3M1 + 3M2 + 3R(1,1) + 2R(2,1) + R(2,3) + R(3,1) + R(3,2) ≥6F1 + 4F2 + 3F3, 3M1 + 3M2 + R(1,3) + 2R(2,1) + 3R(2,2) + R(2,3) + R(3,1) ≥4F1 + 6F2 + 3F3, 3M1 + 3M2 + 2R(1,2) + R(1,3) + 3R(2,2) + R(3,1) + R(3,2) ≥4F1 + 6F2 + 3F3

<a id="S1536"></a>
**Original · PDF p.153:** 证明公式(3.90) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1537"></a>
**Original · PDF p.153:** 4M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,1) + 2R(2,3) + 3R(3,3) ≥4F1 + 5F2 + 6F3, 3M1 + 4M2 + 2R(1,2) + R(2,1) + R(3,1) + 2R(3,2) + 3R(3,3) ≥4F1 + 5F2 + 6F3, 4M1 + 3M2 + R(1,2) + R(1,3) + 3R(2,2) + 2R(3,1) + 2R(3,2) ≥4F1 + 6F2 + 5F3, 3M1 + 4M2 + 2R(1,3) + R(2,1) + 3R(2,2) + 2R(2,3) + R(3,1) ≥4F1 + 6F2 + 5F3, 4M1 + 3M2 + 2R(1,2) + 2R(1,3) + R(2,1) + R(2,3) + 3R(3,3) ≥5F1 + 4F2 + 6F3, 3M1 + 4M2 + R(1,2) + 2R(2,1) + 2R(3,1) + R(3,2) + 3R(3,3) ≥5F1 + 4F2 + 6F3, 4M1 + 3M2 + 3R(1,1) + R(2,1) + R(2,3) + 2R(3,1) + 2R(3,2) ≥6F1 + 4F2 + 5F3, 3M1 + 4M2 + 3R(1,1) + R(1,2) + 2R(1,3) + 2R(2,3) + R(3,2) ≥6F1 + 4F2 + 5F3, 4M1 + 3M2 + 3R(1,1) + 2R(2,1) + 2R(2,3) + R(3,1) + R(3,2) ≥6F1 + 5F2 + 4F3, 3M1 + 4M2 + 3R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + 2R(3,2) ≥6F1 + 5F2 + 4F3, 4M1 + 3M2 + 2R(1,2) + 2R(1,3) + 3R(2,2) + R(3,1) + R(3,2) ≥5F1 + 6F2 + 4F3, 3M1 + 4M2 + R(1,3) + 2R(2,1) + 3R(2,2) + R(2,3) + 2R(3,1) ≥5F1 + 6F2 + 4F3
**English:** 4M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,1) + 2R(2,3) + 3R(3,3) ≥4F1 + 5F2 + 6F3, 3M1 + 4M2 + 2R(1,2) + R(2,1) + R(3,1) + 2R(3,2) + 3R(3,3) ≥4F1 + 5F2 + 6F3, 4M1 + 3M2 + R(1,2) + R(1,3) + 3R(2,2) + 2R(3,1) + 2R(3,2) ≥4F1 + 6F2 + 5F3, 3M1 + 4M2 + 2R(1,3) + R(2,1) + 3R(2,2) + 2R(2,3) + R(3,1) ≥4F1 + 6F2 + 5F3, 4M1 + 3M2 + 2R(1,2) + 2R(1,3) + R(2,1) + R(2,3) + 3R(3,3) ≥5F1 + 4F2 + 6F3, 3M1 + 4M2 + R(1,2) + 2R(2,1) + 2R(3,1) + R(3,2) + 3R(3,3) ≥5F1 + 4F2 + 6F3, 4M1 + 3M2 + 3R(1,1) + R(2,1) + R(2,3) + 2R(3,1) + 2R(3,2) ≥6F1 + 4F2 + 5F3, 3M1 + 4M2 + 3R(1,1) + R(1,2) + 2R(1,3) + 2R(2,3) + R(3,2) ≥6F1 + 4F2 + 5F3, 4M1 + 3M2 + 3R(1,1) + 2R(2,1) + 2R(2,3) + R(3,1) + R(3,2) ≥6F1 + 5F2 + 4F3, 3M1 + 4M2 + 3R(1,1) + 2R(1,2) + R(1,3) + R(2,3) + 2R(3,2) ≥6F1 + 5F2 + 4F3, 4M1 + 3M2 + 2R(1,2) + 2R(1,3) + 3R(2,2) + R(3,1) + R(3,2) ≥5F1 + 6F2 + 4F3, 3M1 + 4M2 + R(1,3) + 2R(2,1) + 3R(2,2) + R(2,3) + 2R(3,1) ≥5F1 + 6F2 + 4F3

<a id="S1538"></a>
**Original · PDF p.153:** 证明公式(3.91) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1539"></a>
**Original · PDF p.153:** 4M1 + 3M2 + R(1,3) + 2R(2,1) + R(2,2) + R(3,1) + 2R(3,2) + 2R(3,3) ≥4F1 + 5F2 + 6F3, 3M1 + 4M2 + 2R(1,2) + R(1,3) + R(2,2) + 2R(2,3) + R(3,1) + 2R(3,3) ≥4F1 + 5F2 + 6F3, 4M1 + 3M2 + R(1,2) + R(2,1) + 2R(2,2) + 2R(2,3) + 2R(3,1) + R(3,3) ≥4F1 + 6F2 + 5F3,
**English:** 4M1 + 3M2 + R(1,3) + 2R(2,1) + R(2,2) + R(3,1) + 2R(3,2) + 2R(3,3) ≥4F1 + 5F2 + 6F3, 3M1 + 4M2 + 2R(1,2) + R(1,3) + R(2,2) + 2R(2,3) + R(3,1) + 2R(3,3) ≥4F1 + 5F2 + 6F3, 4M1 + 3M2 + R(1,2) + R(2,1) + 2R(2,2) + 2R(2,3) + 2R(3,1) + R(3,3) ≥4F1 + 6F2 + 5F3,


<a id="pdf-page-154"></a>
## PDF page 154

<a id="S1540"></a>
**Original · PDF p.154:** 3M1 + 4M2 + R(1,2) + 2R(1,3) + R(2,1) + 2R(2,2) + 2R(3,2) + R(3,3) ≥4F1 + 6F2 + 5F3, 4M1 + 3M2 + R(1,1) + 2R(1,2) + R(2,3) + 2R(3,1) + R(3,2) + 2R(3,3) ≥5F1 + 4F2 + 6F3, 3M1 + 4M2 + R(1,1) + 2R(1,3) + 2R(2,1) + R(2,3) + R(3,2) + 2R(3,3) ≥5F1 + 4F2 + 6F3, 4M1 + 3M2 + 2R(1,1) + R(1,2) + 2R(1,3) + R(2,1) + 2R(3,2) + R(3,3) ≥6F1 + 4F2 + 5F3, 3M1 + 4M2 + 2R(1,1) + R(1,2) + R(2,1) + 2R(2,3) + 2R(3,1) + R(3,3) ≥6F1 + 4F2 + 5F3, 4M1 + 3M2 + 2R(1,1) + 2R(1,2) + R(1,3) + R(2,2) + 2R(2,3) + R(3,1) ≥6F1 + 5F2 + 4F3, 3M1 + 4M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + R(3,1) + 2R(3,2) ≥6F1 + 5F2 + 4F3, 4M1 + 3M2 + R(1,1) + 2R(1,3) + 2R(2,1) + 2R(2,2) + R(2,3) + R(3,2) ≥5F1 + 6F2 + 4F3, 3M1 + 4M2 + R(1,1) + 2R(1,2) + 2R(2,2) + R(2,3) + 2R(3,1) + R(3,2) ≥5F1 + 6F2 + 4F3
**English:** 3M1 + 4M2 + R(1,2) + 2R(1,3) + R(2,1) + 2R(2,2) + 2R(3,2) + R(3,3) ≥4F1 + 6F2 + 5F3, 4M1 + 3M2 + R(1,1) + 2R(1,2) + R(2,3) + 2R(3,1) + R(3,2) + 2R(3,3) ≥5F1 + 4F2 + 6F3, 3M1 + 4M2 + R(1,1) + 2R(1,3) + 2R(2,1) + R(2,3) + R(3,2) + 2R(3,3) ≥5F1 + 4F2 + 6F3, 4M1 + 3M2 + 2R(1,1) + R(1,2) + 2R(1,3) + R(2,1) + 2R(3,2) + R(3,3) ≥6F1 + 4F2 + 5F3, 3M1 + 4M2 + 2R(1,1) + R(1,2) + R(2,1) + 2R(2,3) + 2R(3,1) + R(3,3) ≥6F1 + 4F2 + 5F3, 4M1 + 3M2 + 2R(1,1) + 2R(1,2) + R(1,3) + R(2,2) + 2R(2,3) + R(3,1) ≥6F1 + 5F2 + 4F3, 3M1 + 4M2 + 2R(1,1) + R(1,3) + 2R(2,1) + R(2,2) + R(3,1) + 2R(3,2) ≥6F1 + 5F2 + 4F3, 4M1 + 3M2 + R(1,1) + 2R(1,3) + 2R(2,1) + 2R(2,2) + R(2,3) + R(3,2) ≥5F1 + 6F2 + 4F3, 3M1 + 4M2 + R(1,1) + 2R(1,2) + 2R(2,2) + R(2,3) + 2R(3,1) + R(3,2) ≥5F1 + 6F2 + 4F3

<a id="S1541"></a>
**Original · PDF p.154:** 证明公式(3.92) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1542"></a>
**Original · PDF p.154:** 4M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,1) + 2R(2,3) + 3R(3,2) ≥4F1 + 5F2 + 6F3, 3M1 + 4M2 + 2R(1,2) + R(2,1) + 3R(2,3) + R(3,1) + 2R(3,2) ≥4F1 + 5F2 + 6F3, 4M1 + 3M2 + R(1,2) + R(1,3) + 3R(2,3) + 2R(3,1) + 2R(3,2) ≥4F1 + 6F2 + 5F3, 3M1 + 4M2 + 2R(1,3) + R(2,1) + 2R(2,3) + R(3,1) + 3R(3,2) ≥4F1 + 6F2 + 5F3, 4M1 + 3M2 + 2R(1,2) + 2R(1,3) + R(2,1) + R(2,3) + 3R(3,1) ≥5F1 + 4F2 + 6F3, 3M1 + 4M2 + R(1,2) + 3R(1,3) + 2R(2,1) + 2R(3,1) + R(3,2) ≥5F1 + 4F2 + 6F3, 4M1 + 3M2 + 3R(1,3) + R(2,1) + R(2,3) + 2R(3,1) + 2R(3,2) ≥6F1 + 4F2 + 5F3, 3M1 + 4M2 + R(1,2) + 2R(1,3) + 2R(2,3) + 3R(3,1) + R(3,2) ≥6F1 + 4F2 + 5F3, 4M1 + 3M2 + 3R(1,2) + 2R(2,1) + 2R(2,3) + R(3,1) + R(3,2) ≥6F1 + 5F2 + 4F3, 3M1 + 4M2 + 2R(1,2) + R(1,3) + 3R(2,1) + R(2,3) + 2R(3,2) ≥6F1 + 5F2 + 4F3, 4M1 + 3M2 + 2R(1,2) + 2R(1,3) + 3R(2,1) + R(3,1) + R(3,2) ≥5F1 + 6F2 + 4F3, 3M1 + 4M2 + 3R(1,2) + R(1,3) + 2R(2,1) + R(2,3) + 2R(3,1) ≥5F1 + 6F2 + 4F3
**English:** 4M1 + 3M2 + R(1,2) + R(1,3) + 2R(2,1) + 2R(2,3) + 3R(3,2) ≥4F1 + 5F2 + 6F3, 3M1 + 4M2 + 2R(1,2) + R(2,1) + 3R(2,3) + R(3,1) + 2R(3,2) ≥4F1 + 5F2 + 6F3, 4M1 + 3M2 + R(1,2) + R(1,3) + 3R(2,3) + 2R(3,1) + 2R(3,2) ≥4F1 + 6F2 + 5F3, 3M1 + 4M2 + 2R(1,3) + R(2,1) + 2R(2,3) + R(3,1) + 3R(3,2) ≥4F1 + 6F2 + 5F3, 4M1 + 3M2 + 2R(1,2) + 2R(1,3) + R(2,1) + R(2,3) + 3R(3,1) ≥5F1 + 4F2 + 6F3, 3M1 + 4M2 + R(1,2) + 3R(1,3) + 2R(2,1) + 2R(3,1) + R(3,2) ≥5F1 + 4F2 + 6F3, 4M1 + 3M2 + 3R(1,3) + R(2,1) + R(2,3) + 2R(3,1) + 2R(3,2) ≥6F1 + 4F2 + 5F3, 3M1 + 4M2 + R(1,2) + 2R(1,3) + 2R(2,3) + 3R(3,1) + R(3,2) ≥6F1 + 4F2 + 5F3, 4M1 + 3M2 + 3R(1,2) + 2R(2,1) + 2R(2,3) + R(3,1) + R(3,2) ≥6F1 + 5F2 + 4F3, 3M1 + 4M2 + 2R(1,2) + R(1,3) + 3R(2,1) + R(2,3) + 2R(3,2) ≥6F1 + 5F2 + 4F3, 4M1 + 3M2 + 2R(1,2) + 2R(1,3) + 3R(2,1) + R(3,1) + R(3,2) ≥5F1 + 6F2 + 4F3, 3M1 + 4M2 + 3R(1,2) + R(1,3) + 2R(2,1) + R(2,3) + 2R(3,1) ≥5F1 + 6F2 + 4F3

<a id="S1543"></a>
**Original · PDF p.154:** 证明公式(3.93) 后，基于文件索引的对称性和用户索引的对称性，按例3.3.2 所示流程 进行置换扩展，可得以下派生不等式：
**English:** After the formula has been demonstrated, the symmet after the formula has been demonstrated, the symmetmymyms based on the index of the document and the user index of the user index, the replacement extension is expanded to the following derived variations, based on the symmets symmet symmmetamaxy and symmms of the index of the document and the user index of the user, as the process specified in Example 3.3.2, as Example 3.3.2.

<a id="S1544"></a>
**Original · PDF p.154:** 4M1 + 3M2 + 3R(1,1) + 2R(1,2) + 2R(1,3) + R(2,3) + R(3,2) ≥7F1 + 4F2 + 4F3, 3M1 + 4M2 + 3R(1,1) + 2R(2,1) + R(2,3) + 2R(3,1) + R(3,2) ≥7F1 + 4F2 + 4F3, 4M1 + 3M2 + R(1,3) + 2R(2,1) + 3R(2,2) + 2R(2,3) + R(3,1) ≥4F1 + 7F2 + 4F3, 3M1 + 4M2 + 2R(1,2) + R(1,3) + 3R(2,2) + R(3,1) + 2R(3,2) ≥4F1 + 7F2 + 4F3,
**English:** 4M1 + 3M2 + 3R(1,1) + 2R(1,2) + 2R(1,3) + R(2,3) + R(3,2) ≥7F1 + 4F2 + 4F3, 3M1 + 4M2 + 3R(1,1) + 2R(2,1) + R(2,3) + 2R(3,1) + R(3,2) ≥7F1 + 4F2 + 4F3, 4M1 + 3M2 + R(1,3) + 2R(2,1) + 3R(2,2) + 2R(2,3) + R(3,1) ≥4F1 + 7F2 + 4F3, 3M1 + 4M2 + 2R(1,2) + R(1,3) + 3R(2,2) + R(3,1) + 2R(3,2) ≥4F1 + 7F2 + 4F3,


<a id="pdf-page-155"></a>
## PDF page 155

<a id="S1545"></a>
**Original · PDF p.155:** 附录A 利用对称性扩展紧致不等式
**English:** Appendix A use sym syms extension to a tight and tight, and varying and very non-differentity to the very tight and varying different and different patterns, using symsy syms extensions to expand with syms and different variations in a very tight and very different and very fast and different patterns, using symsy sym sy syts extension with sy different sy differents using sym sys to sy in a tight and different and very different and different differents, using sym sy extension with sy s

<a id="S1546"></a>
**Original · PDF p.155:** 3M1 + 4M2 + R(1,2) + 2R(1,3) + R(2,1) + 2R(2,3) + 3R(3,3) ≥4F1 + 4F2 + 7F3, 4M1 + 3M2 + R(1,2) + R(2,1) + 2R(3,1) + 2R(3,2) + 3R(3,3) ≥4F1 + 4F2 + 7F3
**English:** 3M1 + 4M2 + R(1,2) + 2R(1,3) + R(2,1) + 2R(2,3) + 3R(3,3) ≥4F1 + 4F2 + 7F3, 4M1 + 3M2 + R(1,2) + R(2,1) + 2R(3,1) + 2R(3,2) + 3R(3,3) ≥4F1 + 4F2 + 7F3


<a id="pdf-page-156"></a>
## PDF page 156


<a id="pdf-page-157"></a>
## PDF page 157

<a id="H245"></a>
### 参考文献
**English:** References

<a id="S1547"></a>
**Original · PDF p.157:** [1] Hachem J, Karamchandani N, Diggavi S N. Coded caching for multi-level popularity and access[J]. IEEE Transactions on Information Theory, 2017, 63(5):3108-3141.
**English:** [1] Hachem J, Karamchandani N, Diggavi S N. Coded caching for multi-level popularity and access[J]. IEEE Transactions on Information Theory, 2017, 63(5):3108-3141.

<a id="S1548"></a>
**Original · PDF p.157:** [2] Hachem J, Karamchandani N, Diggavi S. Effect of number of users in multi-level coded caching[C]. 2015 IEEE International Symposium on Information Theory (ISIT). 2015. 1701-1705.
**English:** [2] Hachem J, Karamchandani N, Diggavi S. Effect of number of users in multi-level coded caching[C]. 2015 IEEE International Symposium on Information Theory (ISIT). 2015. 1701-1705.

<a id="S1549"></a>
**Original · PDF p.157:** [3] Marzetta T L. Noncooperative cellular wireless with unlimited numbers of base station antennas[J]. IEEE Transactions on Wireless Communications, 2010, 9(11):3590-3600.
**English:** [3] T L. Noncooperative cellular wireless with unlimited numbers of base station antennas[J]. IEEE Transactions on Wireless Communications, 2010, 9(11):3590-3600.

<a id="S1550"></a>
**Original · PDF p.157:** [4] Wu S, Wang H, Youn C H. Visible light communications for 5g wireless networking systems: from fixed to mobile communications[J]. IEEE Network, 2014, 28(6):41-45.
**English:** [4] Wu S, Wang H, Youn C H. Visible light communications for 5g wireless networking systems: from fixed to mobile communications[J]. IEEE Network, 2014, 28(6):41-45.

<a id="S1551"></a>
**Original · PDF p.157:** [5] Pedarsani R, Maddah-Ali M A, Niesen U. Online coded caching[J]. IEEE/ACM Trans- actions on Networking, 2016, 24(2):836-845.
**English:** [5] Pedarsani R, -Ali M A, Niesen U. Online coded caching[J]. IEEE/ACM Trans- actions on Networking, 2016, 24(2):836-845.

<a id="S1552"></a>
**Original · PDF p.157:** [6] Durisi G, Koch T, Östman J, et al. Short-packet communications over multiple-antenna rayleigh-fading channels[J]. IEEE Transactions on Communications, 2016, 64(2):618-
**English:** [6] Durisi G, Koch T, Östman J, et al. Short-packet communications over multiple-antenna rayleigh-fading channels[J]. IEEE Transactions on Communications, 2016, 64(2):618-

<a id="H246"></a>
### 629.
**English:** 629.

<a id="S1553"></a>
**Original · PDF p.157:** [7] Aggarwal C, Wolf J, Yu P. On optimal batching policies for video-on-demand storage servers[C]. Proceedings of the Third IEEE International Conference on Multimedia Com- puting and Systems. 1996. 253-258.
**English:** [7] Aggarwal C, Wolf J, Yu P. On optimal batching policies for video-on-demand storage servers[C]. Proceedings of the Third IEEE International Conference on Com- puting and Systems. 1996. 253-258.

<a id="S1554"></a>
**Original · PDF p.157:** [8] Maddah-Ali M A, Niesen U. Cache-aided interference channels[J]. IEEE Transactions on Information Theory, 2019, 65(3):1714-1724.
**English:** [8] -Ali M A, Niesen U. Cache-aided interference channels[J]. IEEE Transactions on Information Theory, 2019, 65(3):1714-1724.

<a id="S1555"></a>
**Original · PDF p.157:** [9] Zewail A A, Yener A. Device-to-device secure coded caching[J]. IEEE Transactions on Information Forensics and Security, 2020, 15:1513-1524.
**English:** [9] A, Yener A. Device-to-device secure coded caching[J]. IEEE Transactions on Information Forensics and Security, 2020, 15:1513-1524.

<a id="S1556"></a>
**Original · PDF p.157:** [10] Maddah-Ali M A, Niesen U. Fundamental limits of caching[J]. IEEE Transactions on Information Theory, 2014, 60(5):2856-2867.
**English:** [10] -Ali M A, Niesen U. Fundamental limits of caching[J]. IEEE Transactions on Information Theory, 2014, 60(5):2856-2867.

<a id="S1557"></a>
**Original · PDF p.157:** [11] K P V K, Kumar Rai B, Jacob T. Pareto optimal schemes in coded caching[C]. 2019 IEEE International Symposium on Information Theory (ISIT). IEEE Press, 2019. 2629–2633.
**English:** [11] K P V K, Kumar Rai B, Jacob T. Pareto optimal schemes in coded caching[C]. 2019 IEEE International Symposium on Information Theory (ISIT). IEEE Press, 2019. 2629–2633.

<a id="S1558"></a>
**Original · PDF p.157:** [12] K P V K, Rai B K, Jacob T. Pareto optimal schemes in coded caching: Uncoded prefetching [C]. 2021 IEEE International Symposium on Information Theory (ISIT). 2021. 2537-2541.
**English:** [12] K P V K, Rai B K, Jacob T. Pareto optimal schemes in coded caching: Uncoded prefetching [C]. 2021 IEEE International Symposium on Information Theory (ISIT). 2021. 2537-2541.


<a id="pdf-page-158"></a>
## PDF page 158

<a id="S1559"></a>
**Original · PDF p.158:** [13] Fujishige S. Submodular functions and optimization[M]. Elsevier, 2005.
**English:** [13] Fujishige S. Submodular functions and optimization[M]. Elsevier, 2005.

<a id="S1560"></a>
**Original · PDF p.158:** [14] Yu Q, Maddah-Ali M A, Avestimehr A S. The exact rate-memory tradeoff for caching with uncoded prefetching[J]. IEEE Transactions on Information Theory, 2018, 64(2): 1281-1296.
**English:** [14] Yu Q, -Ali M A, Avestimehr A S. The exact rate-memory tradeoff for caching with uncoded prefetching[J]. IEEE Transactions on Information Theory, 2018, 64(2): 1281-1296.

<a id="S1561"></a>
**Original · PDF p.158:** [15] Chen Z, Fan P, Letaief K B. Fundamental limits of caching: improved bounds for users
**English:** [15] Chen Z, Fan P, Letaief K B. Fundamental limits of caching: improved bounds for users

<a id="E413"></a>
**Equation E413 · PDF p.158 · low confidence**

**Original source text:** with small buffers[J]. IET Communications, 2016, 10:2315-2318.

![Original equation E413](assets/equations/E413.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1562"></a>
**Original · PDF p.158:** [16] Wan K, Tuninetti D, Piantanida P. On caching with more users than files[C]. 2016 IEEE International Symposium on Information Theory (ISIT). 2016. 135-139.
**English:** [16] Wan K, Tuninetti D, Piantanida P. On caching with more users than files[C]. 2016 IEEE International Symposium on Information Theory (ISIT). 2016. 135-139.

<a id="S1563"></a>
**Original · PDF p.158:** [17] Sahraei S, Gastpar M. K users caching two files: An improved achievable rate[C]. 2016 Annual Conference on Information Science and Systems (CISS). 2016. 620-624.
**English:** [17] Sahraei S, Gastpar M. K users caching two files: An improved achievable rate[C]. 2016 Annual Conference on Information Science and Systems (CISS). 2016. 620-624.

<a id="S1564"></a>
**Original · PDF p.158:** [18] Tian C, Chen J. Caching and delivery via interference elimination[J]. IEEE Transactions on Information Theory, 2018, 64(3):1548-1560.
**English:** [18] Tian C, Chen J. Caching and delivery via interference elimination[J]. IEEE Transactions on Information Theory, 2018, 64(3):1548-1560.

<a id="S1565"></a>
**Original · PDF p.158:** [19] Mohammadi Amiri M, Gündüz D. Fundamental limits of coded caching: Improved de- livery rate-cache capacity tradeoff[J]. IEEE Transactions on Communications, 2017, 65 (2):806-815.
**English:** [19] Amiri M, Gündüz D. Fundamental limits of coded caching: Improved de- livery rate-cache capacity tradeoff[J]. IEEE Transactions on Communications, 2017, 65 (2):806-815.

<a id="S1566"></a>
**Original · PDF p.158:** [20] Sengupta A, Tandon R. Improved approximation of storage-rate tradeoff for caching with multiple demands[J]. IEEE Transactions on Communications, 2017, 65(5):1940-1955.
**English:** [20] Sengupta A, Tandon R. Improved approximation of storage-rate tradeoff for caching with multiple demands[J]. IEEE Transactions on Communications, 2017, 65(5):1940-1955.

<a id="S1567"></a>
**Original · PDF p.158:** [21] Wang C Y, Lim S H, Gastpar M. A new converse bound for coded caching[C]. 2016 Information Theory and Applications Workshop (ITA). 2016. 1-6.
**English:** [21] Wang C Y, Lim S H, Gastpar M. A new converse bound for coded caching[C]. 2016 Information Theory and Applications Workshop (ITA). 2016. 1-6.

<a id="S1568"></a>
**Original · PDF p.158:** [22] Ghasemi H, Ramamoorthy A. Improved lower bounds for coded caching[J]. IEEE Trans- actions on Information Theory, 2017, 63(7):4388-4413.
**English:** [22] Ghasemi H, Ramamoorthy A. Improved lower bounds for coded caching[J]. IEEE Trans- actions on Information Theory, 2017, 63(7):4388-4413.

<a id="S1569"></a>
**Original · PDF p.158:** [23] Yu Q, Maddah-Ali M A, Avestimehr A S. Characterizing the rate-memory tradeoff in cache networks within a factor of 2[C]. 2017 IEEE International Symposium on Information Theory (ISIT). 2017. 386-390.
**English:** [23] Yu Q, -Ali M A, Avestimehr A S. Characterizing the rate-memory tradeoff in cache networks within a factor of 2[C]. 2017 IEEE International Symposium on Information Theory (ISIT). 2017. 386-390.

<a id="S1570"></a>
**Original · PDF p.158:** [24] Yeung R. A framework for linear information inequalities[J]. IEEE Transactions on In- formation Theory, 1997, 43(6):1924-1934.
**English:** [24] Yeung R. A framework for linear information inequalities[J]. IEEE Transactions on In- formation Theory, 1997, 43(6):1924-1934.

<a id="S1571"></a>
**Original · PDF p.158:** [25] Tian C. Symmetry, outer bounds, and code constructions: A computer-aided investigation on the fundamental limits of caching[J]. Entropy, 2018, 20(8):603.
**English:** [25] Tian C. Symmetry, outer bounds, and code constructions: A computer-aided investigation on the fundamental limits of caching[J]. Entropy, 2018, 20(8):603.

<a id="S1572"></a>
**Original · PDF p.158:** [26] Hammer D, Romashchenko A, Shen A, et al. Inequalities for shannon entropy and kol- mogorov complexity[J]. Journal of Computer and System Sciences, 2000, 60(2):442-464.
**English:** [26] Hammer D, Romashchenko A, Shen A, et al. Inequalities for shannon entropy and kol- mogorov complexity[J]. Journal of Computer and System Sciences, 2000, 60(2):442-464.


<a id="pdf-page-159"></a>
## PDF page 159

<a id="H247"></a>
### 参考文献
**English:** References

<a id="S1573"></a>
**Original · PDF p.159:** [27] Dougherty R, Freiling C, Zeger K. Linear rank inequalities on five or more variables[J]. CoRR, 2009, abs/0910.0284.
**English:** [27] Dougherty R, Freiling C, K. Linear rank inequalities on five or more variables[J]. CoRR, 2009, abs/0910.0284.

<a id="S1574"></a>
**Original · PDF p.159:** [28] Cao D, Xu Y. Characterizing linear memory-rate tradeoff of coded caching: The \$(n,
**English:** [28] Cao D, Xu Y. Characterizing linear memory-rate tradeoff of coded caching: The \$(n,

<a id="E414"></a>
**Equation E414 · PDF p.159 · low confidence**

**Original source text:** k)=(3, 3)\$ case[J]. CoRR, 2020, abs/2005.05548.

![Original equation E414](assets/equations/E414.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1575"></a>
**Original · PDF p.159:** [29] Niesen U, Maddah-Ali M A. Coded caching with nonuniform demands[J]. IEEE Trans- actions on Information Theory, 2017, 63(2):1146-1158.
**English:** [29] Niesen U, -Ali M A. Coded caching with nonuniform demands[J]. IEEE Trans- actions on Information Theory, 2017, 63(2):1146-1158.

<a id="S1576"></a>
**Original · PDF p.159:** [30] Saberali S A, Lampe L, Blake I F. Full characterization of optimal uncoded placement for the structured clique cover delivery of nonuniform demands[J]. IEEE Transactions on Information Theory, 2020, 66(1):633-648.
**English:** [30] Saberali S A, Lampe L, Blake I F. Full characterization of optimal uncoded placement for the structured clique cover delivery of nonuniform demands[J]. IEEE Transactions on Information Theory, 2020, 66(1):633-648.

<a id="S1577"></a>
**Original · PDF p.159:** [31] Chang C H, Peleato B, Wang C C. Coded caching with full heterogeneity: Exact capacity of the two-user/two-file case[J]. IEEE Transactions on Information Theory, 2022, 68(11): 7060-7076.
**English:** [31] Chang C H, Peleato B, Wang C. Coded caching with full heterogeneity: Exact capacity of the two-user/two-file case[J]. IEEE Transactions on Information Theory, 2022, 68(11): 7060-7076.

<a id="S1578"></a>
**Original · PDF p.159:** [32] Ravindrakumar V, Panda P, Karamchandani N, et al. Private coded caching[J]. IEEE Transactions on Information Forensics and Security, 2018, 13(3):685-694.
**English:** [32] Ravindrakumar V, Panda P, Karamchandani N, et al. Private coded caching[J]. IEEE Transactions on Information Forensics and Security, 2018, 13(3):685-694.

<a id="S1579"></a>
**Original · PDF p.159:** [33] Meel S S, Rajan B S. Secretive coded caching from pdas[C]. 2021 IEEE 32nd Annual In- ternational Symposium on Personal, Indoor and Mobile Radio Communications (PIMRC).
**English:** [33] S, Rajan B S. Secretive coded caching from pdas[C]. 2021 IEEE 32nd Annual In- ternational Symposium on Personal, Indoor and Radio Communications ( ).

<a id="H248"></a>
### 2021. 373-379.
**English:** 2021. 373-379.

<a id="S1580"></a>
**Original · PDF p.159:** [34] Suthan C H H, Chugh I, Krishnan P. An improved secretive coded caching scheme ex- ploiting common demands[C]. 2017 IEEE Information Theory Workshop (ITW). 2017. 66-70.
**English:** [34] Suthan C H, Chugh I, Krishnan P. An improved secretive coded caching scheme ex- ploiting common demands[C]. 2017 IEEE Information Theory Workshop (ITW). 2017. 66-70.

<a id="S1581"></a>
**Original · PDF p.159:** [35] Zewail A A, Yener A. Combination networks with or without secrecy constraints: The impact of caching relays[J]. IEEE Journal on Selected Areas in Communications, 2018, 36(6):1140-1152.
**English:** [35] A, Yener A. Combination networks with or without secrecy constraints: The impact of caching relays[J]. IEEE Journal on Selected Areas in Communications, 2018, 36(6):1140-1152.

<a id="S1582"></a>
**Original · PDF p.159:** [36] Zewail A A, Yener A. Secure caching and delivery for combination networks with asym- metric connectivity[C]. 2019 IEEE Information Theory Workshop (ITW). 2019. 1-5.
**English:** [36] A, Yener A. Secure caching and delivery for combination networks with asym- metric connectivity[C]. 2019 IEEE Information Theory Workshop (ITW). 2019. 1-5.

<a id="S1583"></a>
**Original · PDF p.159:** [37] Nath A K, Karat N S, Deepthi P P. Conventional caching versus coded caching for location- based shared caches[C]. 2025 IEEE Virtual Conference on Communications (VCC). 2025. 1-6.
**English:** [37] Nath A K, Karat N S, Deepthi P. Conventional caching versus coded caching for location- based shared caches[C]. 2025 IEEE Virtual Conference on Communications (VCC). 2025. 1-6.

<a id="S1584"></a>
**Original · PDF p.159:** [38] Peter E, Rajan B S. Multi-antenna coded caching for shared caches with arbitrary user-to-
**English:** [38] Peter E, Rajan B S. -antenna coded caching for shared caches with arbitrary user-to-

<a id="E415"></a>
**Equation E415 · PDF p.159 · low confidence**

**Original source text:** cache association[J]. IEEE Communications Letters, 2023, 27(7):1729-1733.

![Original equation E415](assets/equations/E415.png)

**English note:** The original equation is retained as a page-faithful image crop.


<a id="pdf-page-160"></a>
## PDF page 160

<a id="S1585"></a>
**Original · PDF p.160:** [39] Bao J, Peng X, Liu C, et al. Multilayered decentralized coded caching with nonuni- form popularity and multilevel cache capacity in space–air–ground integrated networks
**English:** [39] Bao J, Peng X, Liu C, et al. decentralized coded caching with nonuni- form popularity and multilevel cache capacity in space–air–ground integrated networks

<a id="E416"></a>
**Equation E416 · PDF p.160 · low confidence**

**Original source text:** [J]. IEEE Internet of Things Journal, 2024, 11(8):13913-13926.

![Original equation E416](assets/equations/E416.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1586"></a>
**Original · PDF p.160:** [40] Motzkin T S, Raiffa H, Thompson G L, et al. 3. the double description method[M]. Prince- ton University Press, 2016. 51-74.
**English:** [40] T S, Raiffa H, Thompson G L, et al. 3. the double description method[M]. Prince- ton University Press, 2016. 51-74.

<a id="S1587"></a>
**Original · PDF p.160:** [41] Hamel A H, Löhne A, Rudloff B. Benson type algorithms for linear vector optimization
**English:** [41] Hamel A H, Löhne A, Rudloff B. Benson type algorithms for linear vector optimization

<a id="E417"></a>
**Equation E417 · PDF p.160 · low confidence**

**Original source text:** and applications[J]. J. of Global Optimization, 2014, 59(4):811–836.

![Original equation E417](assets/equations/E417.png)

**English note:** The original equation is retained as a page-faithful image crop.

<a id="S1588"></a>
**Original · PDF p.160:** [42] Placement algorithms for hierarchical cooperative caching[J]. Journal of Algorithms, 2001, 38(1):260-302.
**English:** [42] Placement algorithms for hierarchical cooperative caching[J]. Journal of Algorithms, 2001, 38(1):260-302.

<a id="S1589"></a>
**Original · PDF p.160:** [43] Meyerson A, Munagala K, Plotkin S A. Web caching using access statistics[C]. ACM- SIAM Symposium on Discrete Algorithms. 2001.
**English:** [43] A, K, Plotkin S A. Web caching using access statistics[C]. ACM- Symposium on Discrete Algorithms. 2001.

<a id="S1590"></a>
**Original · PDF p.160:** [44] Pedarsani R, Maddah-Ali M A, Niesen U. Online coded caching[J]. IEEE/ACM Trans- actions on Networking, 2016, 24(2):836-845.
**English:** [44] Pedarsani R, -Ali M A, Niesen U. Online coded caching[J]. IEEE/ACM Trans- actions on Networking, 2016, 24(2):836-845.

<a id="S1591"></a>
**Original · PDF p.160:** [45] Cao D, Zhang D, Chen P, et al. Coded caching with asymmetric cache sizes and link qualities: The two-user case[J]. IEEE Transactions on Communications, 2019, 67(9): 6112-6126.
**English:** [45] Cao D, D, Chen P, et al. Coded caching with asymmetric cache sizes and link qualities: The two-user case[J]. IEEE Transactions on Communications, 2019, 67(9): 6112-6126.

<a id="S1592"></a>
**Original · PDF p.160:** [46] Yan X, Yeung R W, Zhang Z. An implicit characterization of the achievable rate region for acyclic multisource multisink network coding[J]. IEEE Transactions on Information Theory, 2012, 58(9):5625-5639.
**English:** [46] Yan X, Yeung R W, Z. An implicit characterization of the achievable rate region for acyclic multisource multisink network coding[J]. IEEE Transactions on Information Theory, 2012, 58(9):5625-5639.

<a id="S1593"></a>
**Original · PDF p.160:** [47] Li C, Walsh J M, Weber S. A computational approach for determining rate regions and codes using entropic vector bounds[C]. 2012 50th Annual Allerton Conference on Com- munication, Control, and Computing (Allerton). 2012. 1580-1587.
**English:** [47] Li C, Walsh J M, Weber S. A computational approach for determining rate regions and codes using entropic vector bounds[C]. 2012 50th Annual Allerton Conference on Com- munication, Control, and Computing (Allerton). 2012. 1580-1587.

<a id="S1594"></a>
**Original · PDF p.160:** [48] Xu W, Wang J, Sun J. A projection method for derivation of non-shannon-type information inequalities[C]. 2008 IEEE International Symposium on Information Theory. 2008. 2116-
**English:** [48] Xu W, Wang J, Sun J. A projection method for derivation of non-shannon-type information inequalities[C]. 2008 IEEE International Symposium on Information Theory. 2008. 2116-

<a id="H249"></a>
### 2120.
**English:** 2120.

<a id="S1595"></a>
**Original · PDF p.160:** [49] Löhne A, Weißing B. Equivalence between polyhedral projection, multiple objective lin- ear programming and vector linear programming[J]. Mathematical Methods of Operations Research, 2016, 84.
**English:** [49] Löhne A, Weißing B. Equivalence between polyhedral projection, multiple objective lin- ear programming and vector linear programming[J]. of Operations Research, 2016, 84.

<a id="S1596"></a>
**Original · PDF p.160:** [50] Benson H. An outer approximation algorithm for generating all efficient extreme points in the outcome set of a multiple objective linear programming problem[J]. Journal of Global Optimization, 1998, 13:1-24.
**English:** [50] Benson H. An outer approximation algorithm for generating all efficient extreme points in the outcome set of a multiple objective linear programming problem[J]. Journal of Global Optimization, 1998, 13:1-24.


<a id="pdf-page-161"></a>
## PDF page 161

<a id="H250"></a>
### 参考文献
**English:** References

<a id="S1597"></a>
**Original · PDF p.161:** [51] Li C. On rate region of caching problems with non-uniform file and cache sizes[J]. IEEE Communications Letters, 2017, 21(2):238-241.
**English:** [51] Li C. On rate region of caching problems with non-uniform file and cache sizes[J]. IEEE Communications Letters, 2017, 21(2):238-241.

<a id="S1598"></a>
**Original · PDF p.161:** [52] Ibrahim A M, Zewail A A, Yener A. Coded caching for heterogeneous systems: An optimization perspective[J]. IEEE Transactions on Communications, 2019, 67(8):5321-
**English:** [52] Ibrahim A M, A, Yener A. Coded caching for heterogeneous systems: An optimization perspective[J]. IEEE Transactions on Communications, 2019, 67(8):5321-

<a id="H251"></a>
### 5335.
**English:** 5335.

<a id="S1599"></a>
**Original · PDF p.161:** [53] Zhang J, Lin X, Wang C C, et al. Coded caching for files with distinct file sizes[C]. 2015 IEEE International Symposium on Information Theory (ISIT). 2015. 1686-1690.
**English:** [53] J, Lin X, Wang C, et al. Coded caching for files with distinct file sizes[C]. 2015 IEEE International Symposium on Information Theory (ISIT). 2015. 1686-1690.

<a id="S1600"></a>
**Original · PDF p.161:** [54] Ghaffari Sheshjavani A, Khonsari A, Shariatpanahi S P, et al. Content caching for shared medium networks under heterogeneous users’behaviors[J]. Computer Networks, 2021, 199:108454.
**English:** [54] Ghaffari Sheshjavani A, Khonsari A, Shariatpanahi S P, et al. Content caching for shared medium networks under heterogeneous users’behaviors[J]. Computer Networks, 2021, 199:108454.

<a id="S1601"></a>
**Original · PDF p.161:** [55] Zhang J, Lin X, Wang X. Coded caching under arbitrary popularity distributions[J]. IEEE Transactions on Information Theory, 2018, 64(1):349-366.
**English:** [55] J, Lin X, Wang X. Coded caching under arbitrary popularity distributions[J]. IEEE Transactions on Information Theory, 2018, 64(1):349-366.

<a id="S1602"></a>
**Original · PDF p.161:** [56] Deng Y, Dong M. Fundamental structure of optimal cache placement for coded caching with nonuniform demands[J]. IEEE Transactions on Information Theory, 2022, 68(10): 6528-6547.
**English:** [56] Deng Y, Dong M. Fundamental structure of optimal cache placement for coded caching with nonuniform demands[J]. IEEE Transactions on Information Theory, 2022, 68(10): 6528-6547.


<a id="pdf-page-162"></a>
## PDF page 162
