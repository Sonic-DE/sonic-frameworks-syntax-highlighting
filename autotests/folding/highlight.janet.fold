# Adversarial Janet sample for janet.xml validation.
# Janet's reader accepts every construct here.

(def simple `one backtick`)
(def multi ``two backticks, may hold ` a single one``)
(def triple ```three backticks, may hold `` two```)
(def with-hash `# not a comment in here`)
(def not-an-unquote `raw ,not-unquote ~still-raw`)

(var state @{})
(set state :count ((fn [x] (+ x 1)) 1))
(def not-a-comment "# inside a string")

(def quoted ~(defn ^:private helper [x] ,(string x)))
(def spliced ~(array ,;(range 3)))

(def doubled (map |(* $ 2) [1 2 3]))
(def nested (map |(+ $ (get {:a 1} :a)) @[-1 0 1]))

# hash comment to end of line
# TODO alert words: FIXME BUG WARNING NOTE XXX HACK - rendered via the shared ##Alerts rules
(def hash-comment-test 1) # trailing hash comment with TODO marker
# a semicolon splices the value after it, it doesn't start a comment
(def splice-test [;(range 3) ;[:TODO :FIXME] ;quoted])
(def splice-call (+ ;splice-test 1)) # ; inside a comment, with a FIXME marker

(def radix-binary 2r1011)
(def radix-base36 36rZZ)
(def radix-small 2r11)
(def hex-lower 0xdeadbeef)
(def hex-underscored 0xDEAD_BEEF)
(def underscored 1_000_000)
(def exponent 1e-3)
(def negative-exp -2.5E+10)
(def float 3.14)
(def negative -42)
(def plus-signed +17)
(def radix-leading-zero 02r11)
(def radix-fraction 2r1.01&-11)
(def hex-fraction 0x1.8p-3)
(def leading-point .5)
(def negative-leading-point -.25e3)
(def trailing-point 1.)
(def double-underscore 1__0)
(def typed-numbers [10:n -5:s 0xff:u 2r11:s 1_000:u])
(def not-numbers [..5 a.5 - + ...])

(def escapes "line\n tab\t return\r null\z bell\a esc\e quote\" slash\\")
(def escapes-hex "A\x42 a\x61")
(def escapes-unicode "u\u00e9 U\U0001F600")

(def vector @[1 2 3])
(def table @{:k :v})
(def array-of-arrays @[@[] @[:a :b]])
(def tuple-literal [1 2 3])
(def struct-literal {:a 1 :b 2})

(def keywords [:node :any :input :args :sides :alias :left :right])
(def ns-calls [string/join os/clock math/round peg/match ffi/write])

(defn labeled [xs]
  (label out (each x xs (when (> x 0) (return out)))))

(defn try-form [f]
  (try (f) ([err] (string "caught: " err))))

(def imported (import ./simple :as simple))

(defn short-fn-user [xs] (map |(* $ $) xs))

(defn matching [x]
  (match x
    {:type :point :x px :y py} (+ px py)
    [1 y] y
    _ nil))

(defn nested-longstring-trap []
  # The reader closes a longstring on a run of EXACTLY N backticks,
  # so two shorter runs do not end a two-backtick string:
  ``a ` b``)

(defn keywords-vs-symbols []
  (def :not-a-key 1)
  (def not-a-keyword 2)
  (def not_a_keyword 3)
  (def a-b-c 4))

# keywords that contain "-" or "*" are one word, names that start with a keyword are not keywords
(import* "path" :as p)
(def- private-value 1)
(defn- private-fn [if-value nil?] (if-let [x if-value] (with-dyns [:out x] nil?)))
(defn
  # a comment before the name
  commented-name [] nil)# comment without a space

# longstrings: several lines, several on one line, and closed by the opening length only
(defn documented
  ```
  Returns "x" unchanged, # not a comment,
  and shows `code` and ``more code``.

  (def not-code 1)
  ```
  [x] x)
(def two-strings [`first` second `third`])
(def two-longer [``a ` b`` middle ``c``])
(def buffers [@"buffer" @`long buffer` @``
  second line``])
(def after-strings 1)

(def user@host :key@word)
(def escapes-unicode-long "\U01F600")

# every kind of core macro, and the defining forms that introduce a name
(defdyn *verbose* "Print more.")
(var- counter 0)
(ffi/defbind puts :int [text :string])
(defn core-macros [x &opt y]
  (assert (and x (or y (not x))))
  (cond (= x 1) (++ counter) (> x 2) (+= counter x))
  (case y 1 :one 2 :two)
  (forv i 0 10 (protect (f i)))
  (ev/spawn (-> x (+ 1) (->> (* 2))))
  (as?-> y it (catseq [i :in it] i)))
(def not-macros [condition and-more -->])
