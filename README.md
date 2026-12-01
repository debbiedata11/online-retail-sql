# online-retail-sql
Project for client who is owner of a small UK online gift-ware shop, answering two questions: Which customers is the shop most dependent on, and are they still buying? What do cancellations cost, and which products cause them? Based on data UCI Online Retail II, the shop's transactions from 1 Dec 2009 to 9 Dec 2011, licensed CC BY 4.0 
Definitions: 
Revenue: quantity × unit price on product of non-cancelled invoices, leaving out non-product codes and zero prices.
Cancellation: an invoice whose number starts with "C".
Still buying: a purchase within 90 days of the last date in the data (a quarter, easy for a shop owner to track).
Returning customer: two or more non-cancelled invoices on different days, so a same-day split order doesn't count.
