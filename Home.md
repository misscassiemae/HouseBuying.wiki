Welcome to the HouseBuying wiki!


```mermaid

gantt
dateFormat  YYYY-MM-DD
title Home Sale and New Home Purchase (12-Month Rent)

section Household Manager
Home Preparation         :done, hm1, 2023-04-21, 7d
List Home For Sale       :active, hm2, after hm1, 7d
Review Offers            :hm3, after hm2, 7d
Finalize Sale            :hm4, after hm3, 14d
Coordinate Move          :hm5, after hm4, 7d

section Head Of Household
Find Rental              :done, hh1, 2023-04-21, 7d
Sign Lease               :active, hh2, after hh1, 7d
Move In                  :hh3, after hh2, 7d
Settling In              :hh4, after hh3, 30d
Local Market Exploration :hh5, after hh4, 30d
Market Analysis          :hh6, after hh5, 30d
Property Visits          :hh7, after hh6, 30d
Review Visited Properties:hh8, after hh7, 30d
Narrowing Choices        :hh9, after hh8, 30d
Submit Offer             :hh10, after hh9, 10d
Close On Home            :hh11, after hh10, 14d

section Partner
Home Inspection          :done, p1, after hm1, 7d
Assist With Move         :active, p2, after hm5, 7d
Assist With Exploration  :p3, after hh3, 30d
Assist With Analysis     :p4, after hh6, 30d
Assist With Visits       :p5, after hh7, 30d
Assist With Reviews      :p6, after hh8, 30d
Assist With Closing Process :p7, after hh11, 7d

```

```mermaid
gantt
dateFormat  YYYY-MM-DD
title Home Sale and New Home Purchase (18-Month Rent)

section Household Manager
Home Preparation         :done, hm1, 2023-04-21, 7d
List Home For Sale       :active, hm2, after hm1, 7d
Review Offers            :hm3, after hm2, 7d
Finalize Sale            :hm4, after hm3, 14d
Coordinate Move          :hm5, after hm4, 7d

section Head Of Household
Find Rental              :done, hh1, 2023-04-21, 7d
Sign Lease               :active, hh2, after hh1, 7d
Move In                  :hh3, after hh2, 7d
Settling In              :hh4, after hh3, 30d
Local Market Exploration :hh5, after hh4, 30d
Market Analysis          :hh6, after hh5, 30d
Property Visits          :hh7, after hh6, 30d
Review Visited Properties:hh8, after hh7, 30d
Narrowing Choices        :hh9, after hh8, 30d
Extended Research        :hh10, after hh9, 180d
Submit Offer             :hh11, after hh10, 10d
Close On Home            :hh12, after hh11, 14d

section Partner
Home Inspection          :done, p1, after hm1, 7d
Assist With Move         :active, p2, after hm5, 7d
Assist With Exploration  :p3, after hh3, 30d
Assist With Analysis     :p4, after hh6, 30d
Assist With Visits       :p5, after hh7, 30d
Assist With Reviews      :p6, after hh8, 30d
Assist With Extended Research :p7, after hh9, 180d
Assist With Closing Process :p8, after hh12, 7d


```

```mermaid

gantt
dateFormat  YYYY-MM-DD
title Home Sale and New Home Purchase (24-Month Rent)

section Household Manager
Home Preparation     :hm1, 2023-04-21, 14d
List Home For Sale    :after hm1, 14d
Review Offers         :after List Home For Sale, 14d
Finalize Sale         :after Review Offers, 14d
Coordinate Move       :after Finalize Sale, 14d

section Head Of Household
Find Rental           :hh1, 2023-04-21, 14d
Sign Lease            :after hh1, 14d
Move In               :after Sign Lease, 14d
New Home Search       :after Move In, 700d
Submit Offer          :after New Home Search, 14d
Close On Home         :after Submit Offer, 14d

section Partner
Home Inspection       :after Home Preparation, 14d
Assist With Move      :after Coordinate Move, 14d
Assist With New Home Search :after Move In, 700d
Assist With Closing Process :after Close On Home, 14d

```

