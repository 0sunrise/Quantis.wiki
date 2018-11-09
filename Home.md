### Quantis FAQ

Q. Where can I buy quan?  
A. Quantis is listed on some exchanges.  
[TradeOgre](https://tradeogre.com/exchange/BTC-QUAN)  
[Crex24](https://crex24.com/exchange/QUAN-BTC)  


#### Staking  
Q. What is stake?  
A. It's PoS, one of way of mining.

Q. How can I stake?  
A. It's simple. The detailed conditions are as follows.  
* You have enough coins.  
* The wallet is unlocked(If you have been locked)
* Running PC 24/7 with opening the wallet.  
* It takes you 24 hours to mature coins.

#### Hosting Masternode  
Q. Whats the difference between hotwallet and coldwallet masternode setup?  
A. Hotwallet means holding coins and being a node on the same computer. In contrast, coldwallet means doing them on separate computers.  

Q. Which hosting service should I use?  
A. vultr, DigitalOcean, hiformance.com and so on. The important thing is working 24/7 steadily.  

Q. Which plan should I choose?  
A. It depends on how you want to. If you will run other coins masternode on one VPS at the same time, you need more expensive plan.  
I recommend the following spec :  
5$ per month  
1 CPU  
1GB RAM  
25GB SSD  
Ubuntu 16.04 or Windows server  

Q. Windows or Linux?  
A. You can host masternode both on them. But usually Linux is more cheap.  

Q. How much ROI%?  
A. You can see the following masternode moitoring sites:  
[Masternodecap.com](https://masternodecap.com/coins/QUAN)  
[Nodecheck.io](https://nodecheck.io/currency/QUAN)  
[LiveCoinWatch](https://www.livecoinwatch.com/price/Quantis-QUAN)  
[Masternodes.pro](https://masternodes.pro/stats/quan/statistics)  

Q. Which masternode platform can I use?  
A. You can use [GIN platform](https://p.gincoin.io/#!/) or [Masterpool](https://masterpool.one/)  


Q. Can I run multiple Quantis masternodes on one VPS?  
A. No. You need a different server per a Quantis masternode because of the network stability and decentralization. For example, when nodes are concentrated in one area, the network stops when the servers stop due to a disaster or the like.   

Q. Can I configure a dedicated reward address for masternode payouts?  
A. Yes you can. Add reward address and the ratio in `masternode.conf` on the local PC, then restart the wallet and daemon.  
 `label ip:port privatekey collateraltx index rewardaddress ratio`  
e.g. MN1 111.111.111.111:5050 zxcvbnm12345 238gesv89ssgd3jk 0 Qaaaaaaaa 100  

Q. Where do I find the `coin control` options?  
A. See the guide.  

Q. Where do I put the `addnode=#.#.#.#` and where do I find the IPs?  
A. Usually you don't need this, but when the wallet isn't synced you can solve this problem. You can find the nodes in [Block explorer](https://quantisexplorer.online/network). This `addnode` should be described in `quantis.conf` file.  

Q. How long does it take for coins to mature so that the masternode keeps staying online after I setup?  
A. It depends on amount of masternodes. If there are 200 nodes, perharps it takes 4 to 8 hours.

Q. Why are my masternode rewards less than displayed amounts on the masternode monitoring sites?  
A. Because election of masternode includes randomness.


#### Troubleshooting  
Q. I got the "Could not allocate vin" message when attempting to start the masternode, what should I do?  
A. There are several possible reasons, check the followings:  
 1. There are exactly 5000 quan in the masternode address. You can do it using "coin control".
 2. The wallet is unlocked.  
 3. The wallet is fully synced.  
 4. 15 confirmations is finished after you sent the collateral.  

Q. I setup my masternode and it keeps going offline, pls help?  
A. Logon server, post masternodes status.   
   Status 2--->Check for correct masternode.conf on the local PC and restart quantisd on the VPS.  
   Status 3--->Restart quantisd.  
   Status 8--->Add nodes to quantis.conf on the VPS, restart quantisd and wait for sync.  
   Status 9--->You succeeded in starting node remotely.  

Q. Payout wont go to reward address?  
A. Check masternode.conf for correct configuration, then restart quantisd on the VPS and finally restart maternode from the local wallet.  

Q. I hit `masternode output` in the wallet console and it post me and empty output, what to do?  
A. Best to resend collateral to another address and do the output again imo.  

Q. If you can make sure to write a spot about it showing not in list in the wallet but is showing on the explorer  
A. You need to click on `update` in `My masternodes` tab in the local wallet.  

#### Thank you for your cooperation:  
eosphoros#9821(discord)
