
genlayer dev participation plan (step-by-step)


phase 0 — understand what you’re building

before touching code, align on primitives.

core mental model

layer	what it does

intelligent contracts	ai-powered smart contracts
genvm	execution environment
equivalence principle	consensus for ai outputs
nondeterministic ops	llm, web, randomness
validators	verify ai results


difference vs evm:

python instead of solidity

native web + ai access

nondeterministic execution validated by consensus



phase 1 — environment setup

1. install prerequisites

you need:

node.js ≥ v14

npm

python (3.9+ recommended)

docker (for validators later)



2. install genlayer cli

npm install -g genlayer

verify:

genlayer --version



3. initialize local devnet

genlayer init

during setup you’ll configure:

number of validators (default: 5)

branch (use develop if testing latest features)

llm providers:

openai

anthropic

others


api keys


this generates:

local chain config

validator configs

studio workspace




4. start local simulator

genlayer up

this launches:

local blockchain

validators

genvm

studio ide


access:

http://localhost:3000



phase 2 — studio workflow

what studio gives you

feature	use

code editor	write contracts
deploy panel	push contracts
logs	debug execution
consensus view	validator outputs
state inspector	view storage



validator configuration

inside studio:

1. add llm provider


2. select model (e.g. claude, gpt)


3. set stake (min 1 for local)


4. configure validation rules



this simulates real consensus.



phase 3 — project scaffolding

option a — manual contract

create:

contracts/my_contract.py

basic structure:

# { "Depends": "py-genlayer:test" }
from genlayer import *

class MyContract(gl.Contract):

    def __init__(self):
        pass

    @gl.public.view
    def read_method(self) -> str:
        return "hello genlayer"

    @gl.public.write
    def write_method(self, value: str):
        self.value = value


---

option b — boilerplate repo

fork the official starter:

includes:

vue frontend

contract templates

js sdk wiring


useful for full-stack dapps.


---

phase 4 — contract development

1. contract anatomy

every intelligent contract has:

component	purpose

class extends gl.contract	base runtime
storage vars	persistent state
view methods	reads
write methods	state changes



---

2. decorators

decorator	function

@gl.public.view	read-only
@gl.public.write	state change
@gl.public.write.payable	accepts value



---

3. storage types

primitive

str
bool
u256


---

advanced

dynamic array

from genlayer import DynArray

scores: DynArray[str]

mapping (treemap)

key-value storage.


---

custom storage

from dataclasses import dataclass
from genlayer import allow_storage

@allow_storage
@dataclass
class ScoreEntry:
    user: str
    score: u32


---

phase 5 — ai + nondeterministic features

this is genlayer’s core differentiator.


---

1. web requests

response = gl.nondet.web.request(
    url="https://api.example.com",
    method="GET",
    mode="text"
)

modes:

text

html

screenshot



---

2. llm execution

prompt = "summarize this text"

result = gl.nondet.exec_prompt(
    prompt,
    model="claude-3",
    response_format="json"
)

use cases:

summarization

classification

agents

decision engines



---

3. randomness

seed = gl.nondet.stdin.read_u256()

import random
random.seed(seed)

value = random.randint(1, 100)


---

phase 6 — equivalence principle (consensus)

ai outputs vary → validators must agree.

validation models

type	rule

strict_eq	exact match
comparative	semantic similarity
non-comparative	rule based
custom	leader proposes



---

example

def fetch():
    return gl.nondet.web.request("https://api")

data = gl.eq_principle.strict_eq(fetch)

validators compare outputs before finalizing state.


---

phase 7 — deployment

via cli

genlayer deploy \
  --contract contracts/my_contract.py \
  --args "arg1" 42


---

via js sdk

install:

npm install genlayer-js

deploy:

const deployHash = await client.deployContract({
  code: contractCode,
  args: ["init"]
});


---

phase 8 — contract interaction

read

await client.readContract({
  address: "0x...",
  functionName: "read_method",
  args: []
});


---

write

const hash = await client.writeContract({
  address: "0x...",
  functionName: "write_method",
  args: ["new"]
});

wait receipt:

await client.waitForTransactionReceipt({ hash });


---

phase 9 — debugging + testing

logs

inside contract:

print("debug")
gl.trace("trace log")

filter in studio:

rpc

genvm

consensus



---

profiling

enable:

export GENLAYER_ENABLE_PROFILER=true


---

testing

use pytest:

spin validators

deploy contracts

assert storage



---

phase 10 — validator participation (optional but powerful)

run validators to:

test consensus locally

earn rewards (mainnet)

validate ai outputs



---

requirements

linux

16gb ram

docker

python



---

install node

genlayernode install

run:

genlayernode run -c config.yaml

stake requirement:

42,000 GEN


---

phase 11 — advanced dev features

1. vector stores (embeddings)

from backend.node.genvm.std.vector_store import VectorStore

db = VectorStore(dim=384)

db.insert(
  vector=[0.1, 0.2],
  value="data"
)

used for:

semantic search

memory agents

rag pipelines



---

2. upgradable contracts

proxy pattern:

logic contract upgradeable

state preserved



---

3. error handling

raise gl.UserError("custom error")


---

phase 12 — production launch path

checklist

write contract

add nondeterministic logic

configure equivalence principle

test locally

deploy testnet

integrate sdk frontend

run validators (optional)

deploy mainnet


fastest “hello world → ai dapp” path

1. install cli
2. genlayer init
3. genlayer up
4. write python contract
5. add llm call
6. deploy via studio
7. call via js sdk



high-value dapp ideas to build

ai prediction markets

autonomous trading agents

ai nft generators

onchain copilots

web-scraping oracles

ai governance assistants
