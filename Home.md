Welcome to the test wiki!
    private function getWbsIndex($task)
    {
        $prefix   = "na";
        $idxMain  = ($this->wbsInfo['main'] ?? 0);
        $idParent = $task->parentId;

        if (empty($idParent)) {
            $idxMain += 1;
            $prefix   = "{$idxMain}";
            $this->wbsInfo = ["main" => $idxMain];
        } else if (!empty($this->wbsInfo[$idParent])) {
            $iParent  = $this->wbsInfo[$idParent];
            $iWBS     = $iParent['cnt'] + 1;
            $remain   = $iParent['remain'] - 1;
            $prefix   = "{$iParent['prefix']}.{$iWBS}";
            $this->wbsInfo[$idParent]['cnt']    = $iWBS;
            $this->wbsInfo[$idParent]['remain'] = $remain;
        }

        // add info of task has children
        if ($task->totalChild > 0) {
            $this->wbsInfo[$task->id] = [
                'cnt'    => 0,
                'remain' => $task->totalChild,
                'prefix' => $prefix
            ];
        } else {
            unset($this->wbsInfo[$task->id]);
        }

        return $prefix;
    }