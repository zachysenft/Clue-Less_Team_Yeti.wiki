-- Suggestion table for our database. The table should automatically generated a Suggestion ID number when values get inserted into the table. I also added a Game_ID just so we can manage the records by game 

`CREATE TABLE [Clueless].[Suggestions](`
    `[Suggestion_ID] [int] IDENTITY(1,1) NOT NULL,`
    `[Game_ID] [int] NOT NULL,`
    `[Player] [varchar](25) NOT NULL,`
    `[Room] [varchar](25) NOT NULL,`
    `[Weapon] [varchar](25) NOT NULL,`
    `[Made_By] [int] NOT NULL,`
    `[Winning_Flg] [varchar](1) NOT NULL,`
    `[Is_Accusation] [varchar](1) NOT NULL`
`CONSTRAINT [PK_Suggestion] PRIMARY KEY CLUSTERED`
`(`
   `[Suggestion_ID] ASC`
`)`
`)`