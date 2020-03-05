### All SQL tables with their initial default values:

Accounts:

| AccountID INTEGER PRIMARY KEY | Name TEXT | VK INTEGER | NK INTEGER |
|-------------------------------|-----------|------------|------------|
|                               | Bargeld   | 0          | 0          |

***

Labels:

| LabelID INTEGER PRIMARY KEY | Name TEXT | Color INTEGER |
|-----------------------------|-----------|---------------|
| 1                           | Default   | -1            |

***

Transactions:

V1:

| TransactionID INTEGER PRIMARY KEY | Description TEXT | VK INTEGER | NK INTEGER | Day INTEGER | Month INTEGER | Year INTEGER | AccountID INTEGER REFERENCES Accounts (AccountID) | LabelID INTEGER REFERENCES Labels (LabelID) |
|-----------------------------------|------------------|------------|------------|-------------|---------------|--------------|---------------------------------------------------|---------------------------------------------|

V2:

| TransactionID INTEGER PRIMARY KEY | Description TEXT | VK INTEGER | NK INTEGER | Day INTEGER | Month INTEGER | Year INTEGER | AccountID INTEGER REFERENCES Accounts (AccountID) | LabelID INTEGER REFERENCES Labels (LabelID) | ConnectedTransactionID INTEGER REFERENCES Transactions (TransactionID) |
|-----------------------------------|------------------|------------|------------|-------------|---------------|--------------|---------------------------------------------------|---------------------------------------------|------------------------------------------------------------------------|

***

Options:

V1:

| OptionID INTEGER PRIMARY KEY | OptionValue TEXT |
|------------------------------|------------------|

V2:

| OptionID INTEGER PRIMARY KEY | OptionValue TEXT |
|------------------------------|------------------|
| 1                            | 2                |

V3:

| OptionID INTEGER PRIMARY KEY | OptionValue TEXT |
|------------------------------|------------------|
| 1                            | 3                |

***

StandingOrders:

| OrderID INTEGER PRIMARY KEY | AccountID INTEGER REFERENCES Accounts (AccountID) | LabelID INTEGER REFERENCES Labels (LabelID) | VK INTEGER | NK INTEGER | Description TEXT | OrderType INTEGER | NextDate INTEGER |
|-----------------------------|---------------------------------------------------|---------------------------------------------|------------|------------|------------------|-------------------|------------------|

V3:

| OrderID INTEGER PRIMARY KEY | AccountID INTEGER REFERENCES Accounts (AccountID) | LabelID INTEGER REFERENCES Labels (LabelID) | VK INTEGER | NK INTEGER | Description TEXT | OrderType INTEGER | NextDate INTEGER | ConnectedTransactionAccountID INTEGER REFERENCES Accounts (AccountID) |
|-----------------------------|---------------------------------------------------|---------------------------------------------|------------|------------|------------------|-------------------|------------------|-----------------------------------------------------------------------|

***

TemplateTransactions (TODO in the future):

| TransactionTemplateID INTEGER PRIMARY KEY | Description TEXT | VK INTEGER | NK INTEGER | AccountID INTEGER REFERENCES Accounts (AccountID) | LabelID INTEGER REFERENCES Labels (LabelID) | TemplateName TEXT | TODO: Reverse transaction (bool, accountID) |
|-------------------------------------------|------------------|------------|------------|---------------------------------------------------|---------------------------------------------|-------------------|---------------------------------------------|