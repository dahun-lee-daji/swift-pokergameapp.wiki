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
class "Dealer" as Dealer << (C, DarkSeaGreen) >> { 
  -deck : Deck
  ~init(initMoney:)
  ~shuffleDeck()
  ~sendCard(to:howMany:)
  ~sendStartHand(to:howMany:)
  ~newDeck()
  ~resetSelf() 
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
  ~playersWithoutFold()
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
  ~init()
  ~count()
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
class "CoordinatorDismissible" as CoordinatorDismissible << (P, GoldenRod) protocol >> { 
  ~dismissCoordinator(_:) 
}
class "AppCoordinator" as AppCoordinator << (C, DarkSeaGreen) >> { 
  ~childCoordinators : [Coordinator]
  -vc : MainGameViewController?
  ~init(viewController:)
  ~start()
  ~presentAlert(alert:)
  ~dismissVC(_:)
  ~dismissAll(_:) 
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
class "SeedMoneyViewCoordinator" as SeedMoneyViewCoordinator << (C, DarkSeaGreen) >> { 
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
class "MainGameViewController" as MainGameViewController << (C, DarkSeaGreen) >> { 
  ~pokerGame
  ~coordinator : AppCoordinator?
  ~gameSettingStackView
  ~playerListStackView
  ~playerListScrollView : UIScrollView
  ~userHandStackView
  ~potNCallMoneyStackView
  ~playerStackViewCollection : [UIStackView]
  ~playerHandReloadWithPlayerName(_:)
  ~playerMoneyModified(_:)
  ~potNCallMoneyModified(_:)
  ~updateUI(_:)
  ~seedMoneySettingButtonPushed(_:)
  ~gameStyleChanged(_:)
  ~gamePlayerChanged(_:)
  ~bettingButtonPushed(_:)
  ~viewDidLoad()
  ~viewDidAppear(_:)
  -gameStart()
  -setObservers()
  ~preferredStatusBarStyle : UIStatusBarStyle
  -makeUIs()
  -createPlayerUIs()
  -designateGameSettingStackView()
  -designatePotNCallMoneyStackView()
  -setSegmentController()
  -setSeedMoneyButton()
  -designateUserHandStackView()
  -designatePlayerListScrollStackView()
  -setPlayerStackView(with:pokerScore:money:)
  -createNInsertBettingButtons(to:)
  -createPlayerInfoStackView(with:pokerScore:money:)
  -createCardStackView(with:)
  -setPotNCallMoneyLabel()
  -addCard2CardView(with:stackView:)
  -transformCardStringToCardFileName(with:)
  -updatePlayerUIs()
  -modifyRawCardInfoToDisplay(cards:isUser:)
  -presentWinnerModal(whoIs:)
  ~presentPennilessModal(whoIs:)
  ~presentErrorAlert(error:)
  ~startButtonTapped()
  ~seedMoneyModifyButtonTapped(seedMoney:initPocketMoney:) 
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
  ~startButtonTouched(_:)
  ~clearAreaTouched(_:)
  ~viewDidLoad()
  -designateBulletinBoard()
  -designateStartButton() 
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
  ~cancelButtonPushed(_:)
  ~okButtonPushed(_:)
  ~clearAreaTouched(_:)
  ~nothing(_:)
  ~viewDidLoad()
  -setTextFieldsDelegate()
  -designateBulletinBoard()
  -designateTextFieldStackView()
  -createTextFieldStackView()
  -createOkCancelStackView()
  -designateOkCancelStackView() 
}
PlayingCard *-up- CardSuits: Association
PlayingCard *-up- CardNumber: Association
Deck *-right- PlyingCard: Association
Player *-up- Deck: Association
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

AppCoordinator *-down- SeedMoneyViewCoordinator: child
AppCoordinator *-down- StartButtonViewCoordinator: child

AppCoordinator *-left- MainGameViewController: present
SeedMoneyViewCoordinator *-down- SeedMoneyViewController: present
StartButtonViewCoordinator *-down- StartButtonViewController: present


Player <|-- Dealer : inherits
Coordinator <|.. CoordinatorDismissible : inherits
Coordinator <|-- AppCoordinator : inherits
CoordinatorDismissible <|.. AppCoordinator : confirms to
StartButtonViewCoordinatorDelegate <|-- AppCoordinator : inherits
SeedMoneyChangeViewCoordinatorDelegate <|-- AppCoordinator : inherits
Coordinator <|.. StartButtonViewCoordinatorDelegate : inherits
Coordinator <|-- StartButtonViewCoordinator : inherits
StartButtonViewControllerDelegate <|-- StartButtonViewCoordinator : inherits
Coordinator <|.. SeedMoneyChangeViewCoordinatorDelegate : inherits
Coordinator <|-- SeedMoneyViewCoordinator : inherits
SeedMoneyChangeViewControllerDelegate <|-- SeedMoneyViewCoordinator : inherits
Coordinator <|.. StartButtonViewControllerDelegate : confirms to
BulletinBoardStylePresentable <|.. StartButtonViewController : confirms to
Coordinator <|.. SeedMoneyChangeViewControllerDelegate : confirms to
BulletinBoardStylePresentable <|.. SeedMoneyChangeViewController : confirms to
@enduml
```