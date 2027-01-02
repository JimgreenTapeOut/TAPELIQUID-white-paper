# TAPELIQUID 白皮书

来源：[app.tapeliquid.net/#rules](https://app.tapeliquid.net/#rules)。这一份照网站规则页写下。页面和合约不一致时，以网站这一页和链上合约为准。

## 参数

| 项 | 内容 |
|---|---|
| 硬顶 | 21,000,000 TAPE，8 位小数，无预挖，无团队份额 |
| 日排放 | 每天 7,200。合约里没有改档入口 |
| 减半 | 210,000 × 600 秒，约 4 年。销毁不改变日排放 |
| 权重 | 现在按门数。P = 1。q 不能大于 1 |
| 分配 | 已验证 99%，未验证 1%。开排第一周未验证为 0 |
| 台费 | X Layer 官方 TAPE 池 0.20% 进手续费地址。BSC 质押池：0.20% 留在池内，另 0.20% 进 BSC 多签。其他台另收付出金额的 0.20% |
| 现货 | 工房订单簿已上线。X Layer 官方池可加 BEM/TAPE 与 OKB/TAPE。BSC 另有七个 TAPE 池 |
| 加池锁定期 | X Layer 官方池：三个月、六个月、一年、两年。BSC：90、180、365、730 天。到期才能取 |
| 分红锁仓 | 三个月、六个月、九个月、一年、两年、三年。到期才能取本金 |
| 晶圆与电路锁仓 | 半年、一年、三年、四年、五年。同页可锁 X Layer 的 TAPE 和 BEM，三个月到三年 |
| 一张流片 | 18,000 NAND，或 30,000 LATCH。更大写不进链 |
| 电路何时在 | 回执成功就在链上。页面名单稍后才显示 |
| 电路现货 | 按张。卖方实收 99.8%。日产能价是估算，没开工不是到账。转给别人之后要重新开工 |
| Circuit Punk 合成卡 | 先在 nft.tapeliquid.net 确定，再去 app.tapeliquid.net 交易。每月领一次，当月前 7 天，先到先得。铜片 0.16/0.14，银盖 0.12/0.10，金线 0.08/0.06，极紫外 0.06/0.04，仿极紫外 0.08 |

## 现在链上

| 项 | 内容 |
|---|---|
| BSC 多签 | 0xE51C19aE6E4261Ed329CC54F1120Cf0Ae09364Bd |
| X Layer 多签 | 0xb4D6039394c8B97C3AC3234aa07011B564Fcb88c |
| TAPE 池手续费 | 0x823b9F6A93Ac44Ce5A469823A336c15b6117054D |
| TAPE | 0x8f2d517D3d62019CD8D7F08ae178Be05BBb6EBE3 |
| 挖矿 | 0x60b1b7cae1bbd0e84ac3e1e43f933712f3ab67e8 |
| 代币源码 | [TapeMine.sol](https://github.com/JimgreenTapeOut/TapeOut-TAPELIQUID/blob/main/contracts/TapeMine.sol)、[TapeBsc.sol](https://github.com/JimgreenTapeOut/TapeOut-TAPELIQUID/blob/main/contracts/TapeBsc.sol)。X Layer 只由矿工铸造。BSC 只由桥消息铸造 |
| TAPE 池 | 0x58eaD5b41Cfd3627791D439402dd65571c286484 |
| X Layer TAPE 桥 | 0x9f37862919AD4518c1ab8aC7a05679Ced2f2cE65 |
| BSC TAPE | 0x0870792f4eab9973a2C22f47e8aA599121564bC7 |
| BSC TAPE 池 | 0xc4422b59Cfa67FFD071058052d98fD627fF92aCf |
| 锁仓 | 0xA28390924607F08aaD8d03F512B41b6a1c012Ace |
| 电路锁仓 | 0x06c877cc158d9ca3547220f9fc156f39bce7013c |
| 期限质押 | 0x9D603A45321a3aDbFcAD0E49Fd944Cc281Baa833 |
| 工房现货 | 0xF973e81F656553C0236c4E452Af4EC5B6085680a |
| 0.1 回购 | 0x53fa6A76ce9A3fE08698E04a4E9A674bd77a9DfF |
| 电路 | 0x69F663931209096037474d7C20402232E5C762cA |
| 晶体管 | 0x3FA393d3081AcCff9E7989619B688235F6d3EE3F |
| BSC BEM 永续 | 0x070c66555535e1145275df54f4eEBBfd28d98581 |
| BSC 比特币 | 0x81060936404F7984675c3928731871032b9E8eEE |
| BSC ETH | 0xB059c8951256A5eBBf9051f7d8D19AE0A1798A82 |
| BSC ZEC | 0xc2D7436047ff08afB7A8aB6fFa9cDb73Bb1EDFC6 |
| BSC UP | 0xdcc4f9df12bd2550a2d9292f8894880a85822734，标记 0x4ae9c52a00f5911dc2e792d6761e289a6daf3aec |
| BSC TAI 现货池 | 0x0B68BF3a5af7538F0013F79a3fe0427D3e231B08 |
| BSC TAI 代币 | 0x60A764cc6d9242f272C5605BCF036Fc6A3F2EFbe |
| BSC TAI 永续 | 0x0a87B939F1AeE6cf1a788be92A1EF67c200DC6E4，标记 0xf70fAa4C82bF6F30DD5238102cE52deCeCd90562，保险金 20 USDT |
| X Layer BEM 永续 | 0x46cBAfCA59873E7115dF7825fdBF659BafAc3a51 |
| BSC BEM 币本位 | 0x2653F1a63B6257994Ad2aEBcAd790A227707804f |
| X Layer BEM 币本位 | 0xa0C49fFa4B7941830235cde974d9B2a8420CD375 |
| X Layer TAPE | 0xe08f0f8e056e65e00b2f80cf63fbc0bfc78bab0d，标记 0x6a813faacf11bcbdcb0c13f83a19ba68dd7d85a7 |
| X Layer FAB | 0xb87a0d23a9d5c1f63c2dea9331fbaa1b0c027d0a，标记 0xa6e9f2d6e69ed49c038d120f7c407321951a495b |
| BSC 跟单 | 0x66EFC8E54F84D5349F2445F4A836A503B09F4039 |
| X Layer 跟单 | 0xA270097f263cb935beFE69AbeE7C6BDF02a08494 |
| BSC 借贷 BNB | 0xE81441A86Ef21EBbB48d7aB6F4882781d37275E7 |
| BSC 借贷 BEM | 0xadF37625fd37BD64d9064ed3341a31cD23AE635B |
| X Layer 借贷 OKB | 0xB5bBa7ad9dD9e8F8Ab8B339cA0C7660244816114 |
| X Layer 借贷 TAPE | 0xd37B08cA41B86F020b63b98126A5Bdd2e92d7Db9 |
| X Layer 借贷 BEM | 0x31022B88215D1731C70f3b6eb96bc21764dE83e3 |
| BSC 期贷 | 0x0e8C5Dc56BeB4b0D1209d9F5CbEc91BBa95764A4 |
| X Layer 期贷 | 0xdecd48dae74c03d59c24dc3644b4765e509ac8cb |
| BSC 返佣 | 0xD3B459d2BaA2d24A3661E9C144D59b8b998324E2 |
| X Layer 返佣 | 0xc1eBF74f70cb228A7a4863c3F31271E68585E75b |
| 红包章 | 0x30E48e1FA7B8FF93E213814d7EA3BbF35B28731A |
| BSC 台费 | 0x6E7B7145c10AA01C63918F201Fb4d73f8aeCfF9a，只扣签名人 |
| X Layer 台费 | 0x5a76855251Fa311001319D5f59D7dA9A4c6e87c5，只扣签名人 |
| 不要授权 | 0xC5A63E4c37c23F97558673731196abC30FBFa659。授给它的币，别人可以转走 |

## 产品

现货和永续在交易台。铸造和流片在工房。TAPE 在 X Layer 发行。BSC 上的 TAPE 只对应已锁定的数量，不另增供应。BEM 属于 TapeOut。

练习记录只在这台浏览器里。没有对应合约的事，页面不提供按钮。

## 风险

本页是规则，不是审计，也不是收益承诺。本仓库里的合约不能升级。没有管理员也不等于不能被攻击。浅池上的标记价仍可能被带动。

不通过函数直接转进合约的资产，取不回。页面只授这一笔要用的数量，只打给页面写明的合约。外人不能从这页部署给大家用的合约。新合约只能由该链多签部署。

授权只给被授权的合约用。现货路由、现在的台费、永续、币本位、借贷、期贷和 ALPHA 记分，都只从签名的钱包扣。别人不能拿这笔授权把币转走。无限授权不会自己消失，不用的到授权页改成 0。币本位只授填写的数量。

旧合约 `0xC5A63E4c37c23F97558673731196abC30FBFa659` 的 run 可以由调用者指定任意合约和数据。授给它的额度，别人可以转走。授权页不再列出它。请把额度改成 0。

UP 现货池和 TAI 现货池是可升级代理。UP 的升级权在 `0x765389234ec74AC8e3106b6fafD34Fbb7647bDdc`，TAI 的升级权在 `0x6c41A79D4dC0334AA142929b175A30a2FA66c862`。换过实现之后，已经授出的额度可以被新代码动用。随机地址做不到。

跟单金库存入后，对稳定币是无限授权。有挂单或仓位时不能存，也不能取。有份额的人可以申请退出，满 6 小时后任何人可以平掉这口金库自己的单。申请之后不能再开。金库也只从签名的钱包扣稳定币。

## 现货

BSC 现货走 PancakeSwap。X Layer 的 OKB 走 PotatoSwap，付的是 USDT0（`0x779Ded0c9e1022225f8E0630b35a9b54bE713736`）。台费是付出金额的 0.20%，在池子手续费之外，和兑换在同一次确认里。失败则两边都不发生。

池子深度按当时报价逐档计算，每 15 秒重读，不是挂单。

UP 只在 BSC，走 tapeup.io 官方池 `0xDf40529fa3E797c992272e27B811E59E5f1827Ae`。这个池是代理，实现由上面的升级地址更换。

TAI 现货走内盘池 `0x0B68BF3a5af7538F0013F79a3fe0427D3e231B08`，代币是 `0x60A764cc6d9242f272C5605BCF036Fc6A3F2EFbe`。买入 50% 马上到账，50% 按 14 天释放，不会过期。卖出不受这条例限制。页面只授这一笔要用的数量给这个池。

官方 TAPE 池 `0x58eaD5b41Cfd3627791D439402dd65571c286484`：编号 0 付出 BEM，编号 1 付出 OKB，没有 USDT0。换成 USDT0 要先拿到 OKB 再换。兑换前对不上收到的币就不上链。手续费进 `0x823b9F6A93Ac44Ce5A469823A336c15b6117054D`，不是多签。

X Layer 桥 `0x9f37862919AD4518c1ab8aC7a05679Ced2f2cE65` 锁定已有 TAPE。BSC TAPE `0x0870792f4eab9973a2C22f47e8aA599121564bC7` 只在收到这笔锁定后铸造，8 位小数。没有公开增发。两边所有者是该链多签。

BSC 质押池 `0xc4422b59Cfa67FFD071058052d98fD627fF92aCf`。七个池：BNB/TAPE、DAGOU/TAPE、TAI/TAPE、UP/TAPE、BEM/TAPE、CBTC/TAPE、FAI/TAPE。首笔确定比例，其后按储备比例加入。期限 90、180、365、730 天，到期前不能取出。兑换费 0.20% 留在池内，另 0.20% 进 BSC 多签。年化只算留在池内的那一笔，不是承诺。合约没有管理员。仓位只能由本人到期后取出。

工房订单簿按张卖电路，卖方实收 99.8%。日产能价是估算，没开工不是到账。电路转给别人之后，新主人要在挖矿页重新开工。合约没有批量开工，每张签一次。开工时，转出前还没领的 TAPE 打给上一任。

## 永续

保证金锁进所选链的合约。BSC 用 USDT，X Layer 用 USDT0。资金费每 8 小时结算，单次不超过 ±0.05%。亏到保证金大约一半可以强平。BEM 的强平剩余一半进保险、一半给调用的人，保险不能提取。UP、TAPE、FAB、TAI 的手续费和强平罚金留在保险金。

另有 BEM 币本位，与 USDT 本位分开。保证金和盈亏都是 BEM。挂单费为保证金的 0.20%，进入该链多签。杠杆最高 20 倍。合约只从签名的钱包扣 BEM。强平剩余的一半给调用者，一半留在合约里，不能提取。开仓、吃单、平仓和强平时读取池子近 10 分钟均价。授权填写 BEM 数量。取消则把额度改为 0。

比特币、ETH、ZEC 和 BSC 的 BEM 是 50 倍。UP、TAPE、FAB、TAI 按这一笔保证金：10 美元及以内 50 倍，100 美元及以内 20 倍，超过 100 美元 5 倍。自己的挂单自己不能吃。

BSC 的 BEM、比特币、ETH、ZEC 读各自池子约 10 分钟均价。X Layer 的 BEM 用两口池的 10 分钟均价，现价和均价差过约 3% 不能新开，也不能强平。UP、TAPE、FAB、TAI 每 30 秒最多走动约 0.5%，再取 10 分钟均价，差过约 1% 只能平仓。谁都能调 sync()，只记价。

全体可开名义取多签上限和保险金 × 20 里较小的。TAI 账本现在有 20 USDT 保险金，因此全体可开名义是 400，多签上限仍是 3000。开仓只扣签名人自己的 USDT。

## 借贷和期贷

借贷最多借到抵押的 50%，新借至少 10 美元。欠款超过抵押的 75% 可以代还，并多拿约 5%。利息的 10% 记成多签的存款份额。X Layer 的 TAPE 和 BEM 在价格没跟上时不能存、取、借。只从签名的钱包扣。

X Layer 期贷是 `0xdecd48dae74c03d59c24dc3644b4765e509ac8cb`。第一次记账记下现货，至少隔 1 分钟再记一次，两次相差不超过 2% 才能新借。BEM、TAPE、FAB 要等 OKB 先记好。BSC 期贷是 `0x0e8C5Dc56BeB4b0D1209d9F5CbEc91BBa95764A4`，每 10 分钟最多动 0.5%。

直接转进合约的取不回。

## 奖励和回购

返佣先到先得，不为每个人预留。多签取走返佣要先排队，满 24 小时才能取。

合约任务红包只认发出之后才开的仓，同一张仓只能领一次。仓位还要再开着 5 分钟，满时后一笔领走。每个人自己隔 3 分钟。BEM 和 UP 已允许：BSC `0x872cc51f82908fab675ce8fd15a4ba50076beffe02f29274ac93299cd4c8b54f`，X Layer `0x46cf07e14b7413a445d853044a6fe0548c192a74791adfed042932bb470318ba`。TAI 合约红包是单独一版，已经允许：`0x13134be391424cb4c0ff69b5d10616154b00850c9b590f2484bd7e711f07b7aa`。奖金用 BNB、BEM 或 USDT。买 TAI 现货的任务现在领不了。已经发出的旧红包仍是旧规则，要另发一份。

回购和销毁没有合约强制执行。每个自然月，用当月手续费的 50% 加上用户铸造收入买入 TAPE，再打进黑洞。以当月成交哈希为准。官方铸造不进回购。

## ALPHA

页面估算只看当前地址，最近 14 个 UTC 日。持仓用现在的余额：X Layer 的 TAPE，加上两边的 BEM。不到 5 美元，当天买入也是 0。

领取不认调用者填的数字。记分合约自己算，并且只从签名的钱包扣。没有给任意地址加分的函数。门槛 100，每次扣 10。充值和取回剩余只有该链多签。记分和领取还没有固定地址，多签部署之后页面才记住。

## 地址

X Layer 官方 TAPE 池的 0.20% 进 `0x823b9F6A93Ac44Ce5A469823A336c15b6117054D`。BSC 质押池另有 0.20% 进 BSC 多签，池内再留 0.20% 给份额。其他台费进该链多签。活着的合约在上面的表。

Circuit Punk 基金会地址是 `0xb488b512b8d10cea5944ca2a1702cbd85fe84d7c`。
