列相加即可，注意Null不可加
SELECT  InstallShopID AS '门店ID' ,
               s.SimpleName AS'门店名称' ,
               s.Province AS'省' ,
               s.City AS'市' ,
               s.District AS'区' ,
               ISNULL([1普通], 0)AS '普通订单数',
               ISNULL([6美容], 0)AS '美容订单数',
               ISNULL([9快修超人], 0)AS '快修订单数',
               ISNULL([10服务], 0)AS '服务订单数',
               ISNULL([1普通], 0)+ ISNULL([6美容], 0)+ISNULL([9快修超人], 0)
               + ISNULL([10服务],0)AS '总订单数'
        FROM    (SELECT    InstallShopID ,
                            OrderType ,
                            COUNT(1)AS 'OrderCount'
                 FROM     tbl_OrderWITH (NOLOCK)
                 WHERE    OrderChannel<> N'u门店'
                            AND OrderChannel<>N'u门店自营'
                            AND OrderChannel<>N'v门店货权'
                            AND OrderType<>N'5红冲订单'
                            AND Status <> N'3Installed'
                            AND Status <> N'7Canceled'
                            AND InstallStatus<>N'2Installed'
                            AND InstallShopID>0
                            AND( OrderType= N'1普通'
                                  OR OrderType= N'6美容'
                                  OR OrderType= N'9快修超人'
                                  OR OrderType= N'10服务'
                                )
                 GROUP BY  InstallShopID ,
                            OrderType
               ) p PIVOT( SUM(OrderCount)FOR OrderType IN( [1普通],[6美容],
                                                             [9快修超人], [10服务]) )AS pvt
               LEFT JOINdbo.Shops s WITH( NOLOCK ) ON s.PKID= pvt.InstallShopID
        ORDER BY        总订单数 DESC
