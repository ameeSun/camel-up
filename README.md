# C-AMP-el UP

## A console-based version of the Camel Up board game

```mermaid
---
title: Camel Up example
---
classDiagram
direction TB
    class Board {
        +list camels
        +list players
        +list spectators
        +BettingCards cards
        +Pyramid pyramid
        +bool is_game_over
        +int current_player
        +visualize_board()
        +play_turn()
    }

    class BettingCards {
        +dict bets
        +remove()
        +reset_cards()
        +return_bets()
    }

    class Camel {
        +Color color
        +int position
        +Camel stacked_on_me
        +move_camel()
        +get_position()
        +get_color()
    }

    class Player {
        +int money
        +dict current_bets
        +str name
        +list finish_cards
        +list overall_winner
        +list overall_loser
        +add_money()
        +add_bets()
        +get_money()
    }

    class Pyramid {
        +list dice
        +roll_dice()
        +reset_dice()
        +get_dice()
    }

    class SpectatorTile {
        +int position
        +bool value
        +flip_tile()
        +tile_position()
        +tile_value()
    }

    class MoveType {
        ROLL
        BET
        PLACE_CARD
        BET_FINISH
    }

    class Simulation {
        +Board board
        +get_current_state()
        +simulate_leg()
        +multiple_simulations()
        +expected_value()
    }

    class Color {
        RED
        BLUE
        YELLOW
        PURPLE
        GREEN
    }


    Board --> BettingCards
    Board --> Camel
    Board --> Player
    Board --> Pyramid
    Board --> SpectatorTile
    Board --> MoveType
    Board --> Simulation
    Board --> Color
    BettingCards --> Color
    Camel --> Color
    Player --> Color
    Simulation --> Color
    SpectatorTile --> Color
    Pyramid --> Color

```