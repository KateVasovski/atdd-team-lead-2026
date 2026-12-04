### Портфель акций

Реализуйте следующую пользовательскую историю, используя Outside-In TDD, начиная с приёмочного теста.

**Пользовательская история: портфель**

Как клиент нашего биржевого брокера,
я хочу видеть свой текущий портфель,
чтобы лучше планировать свою финансовую стратегию.

*Сценарий работы с портфелем*

Нужно создать класс, который сможет записывать операции покупки и продажи акций клиента и отображать информацию в соответствии с критериями приёмки. Для простоты можно считать, что в каждый момент времени он работает только с одним пользователем. Цены меняются несколько раз в день и задаются через провайдер цен.

*Критерии вывода портфеля*

```text
Given I bought 1000 shares of "Old School Waterfall Software LTD" on 14/02/1990
And I bought 400 shares of "Crafter Masters Limited" on 09/06/2016
And I bought 700 shares of "XP Practitioners Incorporated" on 10/12/2018
And I sold 500 shares of "Old School Waterfall Software LTD" on 11/12/2018
And the current share value of "Old School Waterfall Software LTD" is $5.75
And the current share value of "Crafter Masters Limited" is $17.25
And the current share value of "XP Practitioners Incorporated" is $25.55
When I print my current portfolio
Then the outcome displayed should be:

company | shares | current price | current value | last operation
Old School Waterfall Software LTD | 500 | $5.75 | $2,875.00 | sold 500 on 11/12/2018
Crafter Masters Limited | 400 | $17.25 | $6,900.00 | bought 400 on 09/06/2016
XP Practitioners Incorporated | 700 | $25.55 | $17,885.00 | bought 700 on 10/12/2018
```
