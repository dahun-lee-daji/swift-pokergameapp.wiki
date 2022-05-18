https://github.com/MarcoEidinger/SwiftPlantUML 를 사용함!
https://www.planttext.com/

UML 코드
```
@startuml
' STYLE START
hide empty members
skinparam shadowing false
' STYLE END

class "GameStyle" as GameStyle << (E, LightSteelBlue) enum >> { 
  ~description : String
  ~sevenCardStud
  ~fiveCardStud
  ~{static} gameTypes : [String]
  ~getStartingCardCount() 
}
class "PlayerCount" as PlayerCount << (E, LightSteelBlue) enum >> { 
  ~description : String
  ~one
  ~{static} availablePlayerCount : [String] 
}
class "CardSuits" as CardSuits << (E, LightSteelBlue) enum >> { 
  ~spade
  ~heart
  ~diamond
  ~club 
}
class "CardNumber" as CardNumber << (E, LightSteelBlue) enum >> { 
  ~one
  ~description : String 
}
class "PokerRank" as PokerRank << (E, LightSteelBlue) enum >> { 
  ~{static} <(_:_:)
  ~none
  ~highCard
  ~onePair
  ~twoPair
  ~tripleCard
  ~straight
  ~backStraight
  ~mountainStraight
  ~flush
  ~fullHouse
  ~fourCard
  ~straightFlush
  ~backStraightFlush
  ~loyalStraightFlush
  ~showAsRankName() 
}
class "BetAction" as BetAction << (E, LightSteelBlue) enum >> { 
  ~description : String
  ~init(action:)
  ~call
  ~half
  ~fold
  ~allIn
  ~start 
}
class "MainGameViewController" as MainGameViewController << (C, DarkSeaGreen) >> { 
  -pokerGame
  ~coordinator : (AlertPresentable &
                            StartButtonCoordinating &
                            SeedMoneyChangeViewCoordinating)?
  -gameSettingStackView
  -playerListStackView
  -playerListScrollView : UIScrollView
  -userHandStackView
  -potNCallMoneyStackView
  -playerStackViewCollection : [(UIStackView,UIStackView)]
  ~viewDidLoad()
  ~viewDidAppear(_:)
  -gameStart()
  -setObservers()
  ~startButtonTapped()
  ~seedMoneyModifyButtonTapped(seedMoney:initPocketMoney:)
  -isValidInformation(with:among:) 
  playerHandReloadWithPlayerName(_:)
  playerMoneyModified(_:)
  potNCallMoneyModified(_:)
  updateUI(_:)
  seedMoneySettingButtonPushed(_:)
  gameStyleChanged(_:)
  gamePlayerChanged(_:)
  bettingButtonPushed(_:) 
}
class "BulletinBoardStylePresentable" as BulletinBoardStylePresentable << (P, GoldenRod) protocol >> { 
  ~bulletinBoard : UIView 
}
class "StartButtonViewControllerDelegate" as StartButtonViewControllerDelegate << (P, GoldenRod) protocol >> { 
  ~startButtonTapped() 
}
class "StartButtonViewController" as StartButtonViewController << (C, DarkSeaGreen) >> { 
  ~coordinator : StartButtonViewControllerDelegate?
  ~bulletinBoard
  -startButton : UIButton
  ~viewDidLoad() 
  -designateBulletinBoard()
  -designateStartButton() 
  startButtonTouched(_:)
  clearAreaTouched(_:) 
}
class "SeedMoneyChangeViewControllerDelegate" as SeedMoneyChangeViewControllerDelegate << (P, GoldenRod) protocol >> { 
  ~modifyButtonPushed(seedMoney:initPocketMoney:) 
}
class "SeedMoneyChangeViewController" as SeedMoneyChangeViewController << (C, DarkSeaGreen) >> { 
  ~coordinator : SeedMoneyChangeViewControllerDelegate?
  ~bulletinBoard
  -seedMoneyTextField
  -pocketMoneyTextField
  -textFieldDelegate
  ~viewDidLoad()
  -addGestures()
  -makeUIs() 
  cancelButtonPushed(_:)
  okButtonPushed(_:)
  clearAreaTouched(_:)
  nothing(_:) 
}
class "Dealer" as Dealer << (C, DarkSeaGreen) >> { 
  -deck : Deck
  ~init(initMoney:)
  ~resetSelf()
  ~newDeck()
  ~shuffleDeck()
  ~sendCard(to:howMany:)
  ~sendStartHand(to:howMany:) 
}
class "PokerGame" as PokerGame << (C, DarkSeaGreen) >> { 
  -currentGameStyle : GameStyle
  -currentPlayerCount : PlayerCount
  -dealer : Dealer
  -players : Players
  -seedMoney : Int
  -callMoney : Int
  -initPocketMoney : Int
  ~pot : Int
  ~init(howManyHands:howManyPlayer:initPocketMoney:)
  ~reset(with:howMany:)
  ~resetDeck()
  ~prepareNextGame()
  ~start()
  ~proceedGame()
  ~determineWinner()
  ~isGameEnd()
  -proceedGameWithoutUser()
  ~modifyMoneySettings(seedMoney:initPocketMoney:)
  ~givePot(to:)
  ~checkPenniless()
  ~playersIncludeDealerWithoutFold()
  ~showParticipatnsInfo(do:)
  ~showGameStyle(do:)
  ~showPotNCallMoney(do:)
  ~bettingPlayers(betAction:)
  -makeBetting(who:betAction:)
  -startBetting() 
}
class "PlayingCard" as PlayingCard << (C, DarkSeaGreen) >> { 
  ~suit : CardSuits
  ~number : CardNumber
  ~init(suit:number:)
  ~init()
  ~toString() 
}
class "Deck" as Deck << (S, SkyBlue) struct >> { 
  -cards : [PlayingCard]
  ~count : Int
  ~init()
  ~shuffle()
  ~popOneCard()
  ~newDeck()
  ~addHandCard(with:)
  ~toStringArray()
  ~removeFirstCard()
  ~union(with:)
  ~firstCard()
  -orderedCardNumbers()
  -cardSuits()
  -isStraight()
  -isFlush()
  -isPair()
  -maxCardNumber()
  ~pokerRankSynthesis() 
}
class "Players" as Players << (C, DarkSeaGreen) >> { 
  -players : [Player]
  ~init(howManyPlayer:initPocketMoney:)
  ~allPlayers()
  ~allPlayersWithoutFold()
  ~resetSelf()
  ~showInfo(do:)
  ~forEach(_:) 
}
class "Player" as Player << (C, DarkSeaGreen) >> { 
  ~description : String
  -hand : Deck
  -name : String
  -initPocketMoney : Int
  -money : Int
  -evaluation : PokerScore
  -didAction : BetAction
  ~isFold
  -isUser : Bool
  ~isPenniless : Bool
  ~init(name:initMoney:isUser:)
  ~resetSelf()
  ~resetSelf(with:)
  ~prepareNextGame()
  ~rankEvaluation()
  -pick5HandCard()
  -combination(with:k:)
  -aiPlayerBetAction()
  ~betting(pot:callMoney:action:)
  ~takeMoney(howMuch:)
  ~isFullHand(stud:)
  ~receiveCard(with:)
  ~showInfo(do:) 
}
class "PokerScore" as PokerScore << (C, DarkSeaGreen) >> { 
  ~pokerRank : PokerRank
  ~highCard : CardNumber?
  ~init(pokerRank:highCard:) 
}
class "AppCoordinator" as AppCoordinator << (C, DarkSeaGreen) >> { 
  ~childCoordinators : [Coordinator]
  -vc : MainGameViewController?
  ~init(viewController:)
  ~start()
  ~dismissVC(_:)
  ~dismissAll(_:) 
  presentAlert(alert:) 
  dismissCoordinator(_:) 
  presentStartButton() 
  startButtonTapped(_:) 
  presentSeedMoneyChangeViewController() 
  modifyButtonPushed(_:seedMoney:initPocketMoney:) 
}
class "StartButtonViewCoordinatorDelegate" as StartButtonViewCoordinatorDelegate << (P, GoldenRod) protocol >> { 
  ~startButtonTapped(_:) 
}
class "StartButtonViewCoordinator" as StartButtonViewCoordinator << (C, DarkSeaGreen) >> { 
  ~childCoordinators : [Coordinator]
  ~delegate : (StartButtonViewCoordinatorDelegate &
                        CoordinatorDismissible)?
  -superVC : UIViewController?
  ~init(_:)
  ~start()
  ~startButtonTapped()
  ~dismissVC(_:)
  ~dismissAll(_:) 
}
class "SeedMoneyChangeViewCoordinatorDelegate" as SeedMoneyChangeViewCoordinatorDelegate << (P, GoldenRod) protocol >> { 
  ~modifyButtonPushed(_:seedMoney:initPocketMoney:) 
}
class "SeedMoneyChangeViewCoordinator" as SeedMoneyChangeViewCoordinator << (C, DarkSeaGreen) >> { 
  ~childCoordinators : [Coordinator]
  ~delegate : (SeedMoneyChangeViewCoordinatorDelegate &
                        CoordinatorDismissible)?
  -superVC : UIViewController?
  ~init(_:)
  ~start()
  ~dismissVC(_:)
  ~dismissAll(_:)
  ~modifyButtonPushed(seedMoney:initPocketMoney:) 
}
class "Coordinator" as Coordinator << (P, GoldenRod) protocol >> { 
  ~childCoordinators : [Coordinator]
  ~start()
  ~dismissVC(_:)
  ~dismissAll(_:) 
}
class "CoordinatorDismissible" as CoordinatorDismissible << (P, GoldenRod) protocol >> { 
  ~dismissCoordinator(_:) 
}
class "AlertPresentable" as AlertPresentable << (P, GoldenRod) protocol >> { 
  ~presentAlert(alert:) 
}
class "StartButtonCoordinating" as StartButtonCoordinating << (P, GoldenRod) protocol >> { 
  ~presentStartButton() 
}
class "SeedMoneyChangeViewCoordinating" as SeedMoneyChangeViewCoordinating << (P, GoldenRod) protocol >> { 
  ~presentSeedMoneyChangeViewController() 
}

PlayingCard *-up- CardSuits: Association
PlayingCard *-up- CardNumber: Association
Deck *-up- PlyingCard: Association
Player *-left- Deck: Association
Player *-up- PokerScore: Association
Player *-up- BetAction: Association
Players *-up- "many" Player: Association
PokerGame *-up- Players: Association
PokerGame*-up- Dealer: Association
PokerGame*-up- GameStyle: Association
PokerGame*-up- PlayerCount: Association
PokerScore *-up- PokerRank: Association
PokerScore *-up- CardNumber: Association
MainGameViewController *-down- PokerGame: Association


StartButtonCoordinating <|-up- AppCoordinator: inherits
StartButtonViewController <|-up- StartButtonViewCoordinator: present
SeedMoneyChangeViewCoordinating <|-up- AppCoordinator: inherits
SeedMoneyChangeViewController <|-up- SeedMoneyChangeViewCoordinator: present

MainGameViewController <|-- AppCoordinator: present

BulletinBoardStylePresentable <|-up- StartButtonViewController : confirms to
BulletinBoardStylePresentable <|-up- SeedMoneyChangeViewController : confirms to
Player <|-- Dealer : inherits
Coordinator <|-- AppCoordinator : inherits
AlertPresentable <|-up- AppCoordinator : inherits
CoordinatorDismissible <|-up- AppCoordinator : inherits
StartButtonViewCoordinatorDelegate <|-- AppCoordinator : inherits
SeedMoneyChangeViewCoordinatorDelegate <|-- AppCoordinator : inherits
Coordinator <|-- StartButtonViewCoordinator : inherits
StartButtonViewControllerDelegate <|.. StartButtonViewCoordinator : confirms to
Coordinator <|-- SeedMoneyChangeViewCoordinator : inherits
SeedMoneyChangeViewControllerDelegate <|.. SeedMoneyChangeViewCoordinator : confirms to

@enduml
```